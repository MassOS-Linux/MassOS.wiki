# Installing MassOS Manually
This guide provides instructions on how to manually install MassOS from the rootfs image, instead of using the Live ISO image (which is the recommended method described in [Installing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Installing-MassOS)).

Manual installation is not recommended unless you need to tweak the installation in some way or deploy using an obscure method.

## Downloading The MassOS Rootfs
MassOS was discontinued at the end of 2022, and the final "stable" version is **2022.10**, which can be downloaded from the [Releases](https://github.com/MassOS-Linux/MassOS/releases) page.

As of early 2025, development was picked up and MassOS entered an experimental phase. If you want to try out MassOS today, **we strongly recommend using these, instead of the outdated 2022.10 version**. Experimental builds of MassOS can be downloaded from [here](https://archive.massos.org/builds/).

Make sure you download the rootfs **.tar.zst** file as opposed to the ISO file if you want to install it manually.

If you want to compile MassOS yourself, see [Building MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Building-MassOS).

## Starting the installation
A manual installation requires an existing GNU/Linux system to be in-use.

## Partitioning the disk
Like every other operating system, MassOS needs to be installed on a partition. Only ext4 and btrfs are officially supported by the MassOS developers - though you may be able to use other filesystems supported by MassOS.

The root partition should be at minimum 16GB in size, but ideally (if possible) 32GB or higher, especially if you intend to use the system for meaningful productivity.

If you're using UEFI, you must also have a small EFI system partition to store the UEFI bootloader files. The EFI system partition must be FAT32. If another operating system uses an existing EFI partition, MassOS can share it, without conflicting, and you don't need to format it. The suggested size is 100MB-500MB.

You can partition your disks using a command-line partition editor like `fdisk` or a GUI partition editor such as Gparted.

## Formatting the partitions
To format the root filesystem, run the following command, replacing `XY` with your actual partition, such as `a1` for `/dev/sda1`:
```
sudo mkfs.btrfs -L "MassOS" /dev/sdXY
```
Or, for ext4 instead of btrfs:
```
sudo mkfs.ext4 -L "MassOS" /dev/sdXY
```

If you're using UEFI and don't have an existing EFI system partition, format the new one (do **NOT** run this command if you have an existing ESP used by another OS, and this may render the other OS unbootable):
```
sudo mkfs.fat -F32 -n "EFI SYSTEM" /dev/sdXY
```

## Mounting the partitions
Create a clean directory for the MassOS partition to be mounted to:
```
sudo mkdir -p /mnt/massos
```
Mount the new root filesystem for MassOS:
```
sudo mount /dev/sdXY /mnt/massos
```
If you're using UEFI, create the necessary directory and mount the ESP:
```
sudo mkdir -p /mnt/massos/boot/efi
sudo mount /dev/sdXY /mnt/massos/boot/efi
```
## Creating a swap file
Swap is a reserved area on the disk which can act as an emergency RAM backup in case the system RAM becomes full. You can optionally decide to create a swap file for the new system, if you feel it will be necessary. We recommend using a swap file if you have less than 8GB of system RAM.

The process of creating a swap file on most filesystems is the following (2G is used as an example size, you can increase or decrease it as desired):
```
fallocate -l 2G /mnt/massos/swapfile
chmod 0600 /mnt/massos/swapfile
mkswap /mnt/massos/swapfile
```
However, on the btrfs filesystem specifically, you must instead use the following single command:
```
btrfs filesystem mkswapfile --size 2G /mnt/massos/swapfile
```

Use either of the above sets of commands, depending on which filesystem you are using for the root partition.

## Installing the base system
Run this command to install the base system onto your MassOS partition:
```
sudo tar -xpf "massos-<VERSION>-rootfs-<ARCH>-<VARIANT>.tar.zst" -C /mnt/massos
```
**NOTE:** Make sure you replace the angled bracket fields with the actual version of MassOS you are installing as well as your CPU architecture. For example:
```
sudo tar -xpf "massos-experimental-20250824-rootfs-x86_64-xfce.tar.zst -C /mnt/massos
```

## Generating the /etc/fstab file
The `/etc/fstab` file contains a list of filesystems to be automatically mounted on boot.

You must edit the `/mnt/massos/etc/fstab` file and enter the correct entries for your partitions. For each partition you need, uncomment the line beginning `UUID=`, and then replace the placeholder `x` characters with the UUID of your disk. **You can use `sudo blkid` to view the UUIDs of partitions.**

An example `/etc/fstab` file for a Legacy BIOS system on ext4 without swap might look like this (notice how only the partitions needed have the UUID line uncommented):
```sh
# Root filesystem:
UUID=539db496-6dfc-4c80-91b6-11cd278ba43c / ext4 defaults 1 1

# EFI system (UEFI only):
#UUID=xxxx-xxxx /boot/efi vfat umask=0077 0 2

# Swap file (optional):
#/swapfile none swap sw 0 0
```
An example `/etc/fstab` file for a UEFI system on btrfs with swap might look like this:
```sh
# Root filesystem:
UUID=539db496-6dfc-4c80-91b6-11cd278ba43c / btrfs defaults 1 1

# EFI system (UEFI only):
UUID=2712-B165 /boot/efi vfat umask=0077 0 2

# Swap file (optional):
/swapfile none swap sw 0 0
```
When you're finished, save and close the file. It may be worth double-checking you're entries are correct by running `cat /mnt/massos/etc/fstab` to view them. Mistakes in this file could prevent your system from booting.

## Entering the chroot environment
While your system has a built-in `chroot` tool, you should use `mass-chroot` from the MassOS source repository. This is a wrapper around `chroot` which ensures virtual kernel file systems are mounted correctly.
```
curl -fLO https://raw.githubusercontent.com/MassOS-Linux/MassOS/development/utils/programs/mass-chroot
chmod 755 mass-chroot
sudo ./mass-chroot /mnt/massos
```

## Setting the path correctly.
Entering the chroot by default keeps the same PATH as whatever your host system uses. This may be incorrect for MassOS, so set a simple path correctly now (this will be automatically expanded to include additional directories once you are booted into the full system - such directories aren't needed for this setup process):
```
export PATH=/usr/local/bin:/usr/bin
```

## Generating a machine-id.
The installation must have a unique machine-id, which distinguishes it from other machines on the network and other installations of MassOS. Generate it with the following command:
```
systemd-machine-id-setup
```

## Generating SSH host keys.
If you plan to use OpenSSH in any capacity, you must generate SSH host keys for the system. Do this by running the following command. The command is safe to run (and will produce no output) if the host keys already exist:
```
ssh-keygen -A
```

## Setting the system locale and keyboard layout
A list of locales can be found in the `/etc/locales` file. Edit this file using `nano` or `vim`, and uncomment the lines of any locales you need. Note that if you're a US user that only requires the `en_US.UTF-8` locale, you don't need to edit this file since `en_US.UTF-8` is uncommented by default.

Generate the locales by running the following command:
```
mklocales
```
If you require the default locale to be something other than `en_US.UTF-8`, edit the `/etc/locale.conf` file and replace `LANG=en_US.UTF-8` with your desired locale.

The default keyboard layout is `us`, which is ideal for users of the US QWERTY layout. If you require a different layout, edit `/etc/vconsole.conf` and replace `KEYMAP=us` with any other keymap. A full list of available keymaps, along with descriptions about them, can be found [here](https://github.com/DanielMYT/osinstallgui/blob/main/data/keymaps.desc).

For example: The keymap for British QWERTY is `uk`, so the entry would be `KEYMAP=uk`. The keymap for French AZERTY users is `fr`, so the entry would be `KEYMAP=fr`.
## Setting the timezone
You can run `tzselect` to find your timezone in the *Region/City* format. It will ask you a few questions about where you live, and return your timezone.

Set the timezone with the following command:
```
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
For example: For *America/New_York*:
```
ln -sf /usr/share/zoneinfo/America/New_York /etc/localtime
```
## Setting the hardware clock
```
hwclock --systohc
```
The above command will set the hardware clock to UTC, as this is expected by most Unix and Unix-like systems. However, this may cause the time to display incorrectly in Windows if you are dual-booting. This can be fixed with a simple Windows registry tweak, described in [Dualbooting with Windows](https://github.com/MassOS-Linux/MassOS/wiki/Dualbooting-with-Windows).

## Setting the root password
Decide on a secure password for the root account, and set it with the following command:
```
passwd
```
A combination of letters, numbers and symbols, and 8+ characters is recommended for a secure password. If you can't think of a secure password, running `pwmake 64` will generate a reasonably secure one for you.

## Adding a new user
Adding a separate user is strongly recommended for desktop use since logging in as root means that a single bad action could cause irreversable damage to your system. Add a user (who will by default be an administrator of the system) with the following command:
```
useradd -c "<Your Full Name Here>" -G wheel -ms /usr/bin/bash <your-username>
```
Replacing the angled bracket fields as appropriate, for example:
```
useradd -c "John Smith" -G wheel -ms /usr/bin/bash john
```
Now set up the password for the new user:
```
passwd <yourusername>
```
Again, for example:
```
passwd john
```

If you later wish to add additional users to the system, simply repeat the above commands. Omit `-G wheel` if you do not want them to be administrators of the system. If you still want them to be able to manage network connections and/or printers despite being unpriveleged, then replace `wheel` with `netdev` or `lpadmin` respectively, or `netdev,lpadmin` (comma-separasted) for both.

## Generating the initramfs
An initramfs is a temporary filesystem used to load any necessary drivers and mount the real root filesystem. Generate an initramfs by running this command:
```
mkinitramfs "$(cat /usr/share/massos/.krel)"
```
The argument `"$(cat /usr/share/massos/.krel)"` will resolve to the kernel version of the build. Passing it in this way is needed, since `mkinitramfs` cannot auto-detect the kernel version, as the host system's kernel version will differ to the kernel version of the new MassOS installation. Subsequent runs of `mkinitramfs`, after you are rebooted into the full system, will **NOT** require passing this argument, and you can just run `mkinitramfs` on its own.

## Installing the GRUB bootloader
**WARNING:** Incorrectly installing/configuring the GRUB bootloader can make your system unbootable. Make sure you have a rescue disk bootable (such as a USB flash drive) for the (very low) chance that this may happen.

### Legacy BIOS systems
On legacy systems, run the following command to install the GRUB bootloader, where `X` is your actual hard disk (NOT the individual partition):
```
grub-install --target=i386-pc /dev/sdX
```
No further steps are required for legacy BIOS systems. Proceed to **Generating the GRUB configuration file** below.

### UEFI systems
On UEFI systems, you must first make sure `/sys/firmware/efi/efivars` is mounted in the chroot environment. If it isn't, the `grub-install` command below will fail:
```
mountpoint -q /sys/firmware/efi/efivars || mount -t efivarfs efivarfs /sys/firmware/efi/efivars
```
Now install GRUB with the following command:
```
grub-install --target=x86_64-efi
```
This installs the UEFI bootloader `EFI\massos\grubx64.efi` to the EFI system partition and creates a UEFI bootorder entry called `massos`. On secure-boot-supported builds, it also installs the UEFI shim loader to `EFI\massos\shimx64.efi`.

Alternatively (or as well as), you can install GRUB to the fallback location, `EFI\BOOT\BOOTX64.EFI`. This is only needed if you're installing MassOS to a removable drive, or if your UEFI firmware is buggy and doesn't support UEFI bootorder variables. Do not run this if another OS depends on the fallback bootloader:
```
grub-install --target=x86_64-efi --removable
```

**NOTE:** If you are installing onto an **aarch64** host system as opposed to **x86_64**, you must replace the `--target=x86_64-efi` parameter with `--target=arm64-efi` in the above command(s).

### Note on UEFI Secure Boot
MassOS supports UEFI Secure Boot, but you will need to import the MassOS secure boot certificate into your firmware before you can boot MassOS under secure boot. It may be easier to just disable secure boot outright if you don't need it. See [UEFI Secure Boot](https://github.com/MassOS-Linux/MassOS/wiki/UEFI-Secure-Boot) for in-depth information on this, including how to disable secure boot, and how to import the MassOS certificate into your firmware. The aforementioned article also contains important considerations to be aware of when using MassOS with secure boot.

## Generating the GRUB configuration file
You can customise your GRUB bootloader by editing the `/etc/default/grub` file. Comments in that file explain what the options do. Alternatively, leave it and use the MassOS recommended defaults.

Generate `/boot/grub/grub.cfg` by running the following command:
```
grub-mkconfig -o /boot/grub/grub.cfg
```
By default, the GRUB configuration file created from the above command is supposed to auto-detect other operating systems and add them as menu entries if found. Unfortunately, due to a known bug in the **os-prober** program, which GRUB uses to scan for other operating systems, Windows may fail to be automatically added to the menu while you are in the chroot environment. To resolve this, simply re-run the above command **AFTER** you have rebooted into your new installation. Doing so will make Windows be successfully detected and added to the boot menu, as expected in a dual-boot setup. You can ignore this if you are not dual-booting with Windows.

## Unmounting and rebooting
First unmount `/sys/firmware/efi/efivars` if it was manually mounted at the "Installing the GRUB bootloader":
```
mountpoint -q /sys/firmware/efi/efivars && umount /sys/firmware/efi/efivars
```
Exit the chroot:
```
exit 0
```
Now, unmount the filesystems:
```
sudo umount -R /mnt/massos
```
Optionally remove the mountpoint directory:
```
sudo rmdir /mnt/massos
```
Now reboot your system, either graphically or with the following command:
```
sudo shutdown -r now
```
Congratulations, MassOS is installed! We hope you enjoy your MassOS experience!

## What next?
For general information on how to make the most out of your new installation, have a look at [Post-Installation](https://github.com/MassOS-Linux/MassOS/wiki/Post-Installation). It contains information on how to do things like install software, customise your desktop, amongst other useful tips.
