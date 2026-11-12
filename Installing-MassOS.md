# Installation Guide
This page will guide you through the installation process of MassOS using the Live CD ISO file.

Before installing, you may wish to read [About MassOS](https://github.com/MassOS-Linux/MassOS/wiki/About-MassOS) to find out more about the operating system, what its goals are, and its differences compared to other distributions of GNU/Linux.

**NOTE:** This guide is dedicated to installing MassOS using the Live CD ISO file. To upgrade a MassOS installation, see [Upgrading MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Upgrading-MassOS). To repair a MassOS installation, see [Repairing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Repairing-MassOS). To install MassOS manually, see [Manual Installation](https://github.com/MassOS-Linux/MassOS/wiki/Manual-Installation). To build MassOS from source, see [Building MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Building-MassOS).

# System Requirements
- **64-bit** CPU.
- **16GB** of disk space.
- **2GB** of RAM.
- **4GB** USB flash drive (for live environment and installer).
- **1024x720** or higher screen resolution.
- **UEFI** or **Legacy BIOS** boot mode.

**NOTE:** If you intend to install MassOS in a virtual machine (VM), using software such as **VMware** or **VirtualBox**, please see the complementary [MassOS on Virtual Machines](https://github.com/MassOS-Linux/MassOS/wiki/MassOS-on-Virtual-Machines) page. This contains detailed information on which VM software is supported, and how to correctly set up and configure the virtual machine for MassOS.

# GPU Support
The following GPUs are fully supported by MassOS out of the box, and do not require any configuration or additional software installation:

- Nearly all Intel/AMD integrated and discrete GPUs from ~2010 and onwards.
  - Note that a GPU supporting Vulkan may be required for full GPU utilization potential in certain applications (e.g. games).

The following GPUs are fully supported by MassOS out of the box, but may require additional configuration or additional software installation to get fully working:

- Modern NVIDIA GPUs (16XX/20XX series and newer).
  - These GPUs are supported via the [NVIDIA open source kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules), which are included out of the box on MassOS. However, advanced configuration may require installation of NVIDIA's control panel application, which is not included by default MassOS due to it being proprietary/non-free software.

The following GPUs have limited support in MassOS:

- Older NVIDIA GPUs (10XX/9XX series and older).
  - These GPUs may be able to run on the Linux kernel's in-tree **nouveau** driver, which gets blacklisted by default due to causing conflicts with newer GPUs using the NVIDIA open source kernel modules. You may have to boot with the `nomodeset` kernel parameter initially, then un-blacklist **nouveau**, and then reboot normally. Advanced functionality may be limited.

The following virtual GPUs (used by various VM programs) are supported on MassOS:

- Virtio
  - Can be used by QEMU/KVM-based virtual machines, and utilises the host GPU for enhanced 3D acceleration under the virtual machine.
- QXL
  - Simpler virtual GPU for QEMU/KVM virtual machines. Only supports 2D acceleration.
- VMware SVGA
  - Used by VirtualBox and VMware. Supports 3D acceleration if enabled in the VM's settings.

The following GPUs are supported on **aarch64** platforms:

- Integrated GPUs of most ARM SOCs.
- AMD and NVIDIA discrete GPUs (as previously outlined).
  - Please be aware that Intel discrete GPUs are **NOT** supported on **aarch64** platforms. This is due to [Intel's drivers using x86_64 specific code](https://github.com/intel/media-driver/issues/1903), not a MassOS-specific limitation.

Please refer to the following articles for more in-depth information about the respective GPUs:

- NVIDIA GPUs: [Using NVIDIA GPUs](https://github.com/MassOS-Linux/MassOS/wiki/Using-NVIDIA-GPUs)
- Virtual GPUs (VMs): [MassOS on Virtual Machines](https://github.com/MassOS-Linux/MassOS/wiki/MassOS-on-Virtual-Machines)

# Downloading MassOS
Note that this guide is dedicated to installing newer versions (**2026.09** and up) which use the [osinstallgui](https://github.com/DanielMYT/osinstallgui) graphical installer, as opposed to the older TUI-based installer (**2022.10** and below). The newer builds can be downloaded from [this web server](https://archive.massos.org/builds/). In any case, you want to download the file ending with the name `.iso`, which is the Live ISO image. Do not download the `.tar.zst` file, as that is the raw rootfs tarball designed for manually installing. The files ending in `.b2` are Blake-2 checksum files which can be used to verify your download. Newer builds are also published with a detached GPG signature `.asc` file - signed by [this GPG key](https://dmassey.net/files/dmassey-2025.asc), and can be used to verify the integrity of your download as well as (or instead of) the Blake-2 checksum file.

Note that, currently, we only provide builds with the Xfce desktop environment. GNOME is no longer supported, and no further development on it is planned for the forseeable future. This article will no longer contain information about the differences between the two desktop environments unless development for GNOME on MassOS is resumed at any point in the future.

Note also that we now include device firmware by default in MassOS ISO images, and no longer support ISO images without firmware. For more information on the rationale behind this decision, see [MassOS and Free Software](https://github.com/MassOS-Linux/MassOS/wiki/MassOS-and-Free-Software).

# Verifying your download (optional)
Official builds are produced with **Blake-2** checksum files (`.b2`) as well as **GPG** detached signatures (`.asc`). Either or both of these methods can be used to verify the integrity of your download, if you wish to do so.

The integrity verification process is optional, if you don't wish to do it, you can skip ahead to the section titled **Writing the ISO to a USB flash drive**.

## Checksum verification
Download the corresponding `.iso.b2` checksum file from the same location as you downloaded the MassOS build. Place the `.iso.b2` file alongside the downloaded `.iso` file. Verify it by using one of the following sets of commands, depending on your operating system.

### GNU/Linux, macOS, BSD, Unix-like
Open a terminal _in the same directory as the download is located_ and run the following command:
```
b2sum -c <name-of-downloaded-build>.iso.b2
```
The output should say `OK` to indicate the validation was successful. Alternatively, if your platform's `b2sum` program doesn't support the `-c` option for some reason, you can instead just compute the hash of the download file using `b2sum <name-of-downloaded-build>.iso`, and compare the output to the contents of the `.iso.b2` file.

### Windows
Open a **PowerShell** window (NOT command prompt) _in the same directory as the download is located_ and run the following commands (this will download a Blake-2 checksum verifier to a temporary directory and run it, working around the fact that Windows itself does not have inbuilt support for validating Blake-2 checksums):
```
Invoke-RestMethod https://github.com/uutils/coreutils/releases/download/0.6.0/coreutils-0.6.0-x86_64-pc-windows-msvc.zip -OutFile ${Env:TEMP}\coreutils.zip
Expand-Archive ${Env:TEMP}\coreutils.zip -DestinationPath ${Env:TEMP} -Force
& ${Env:TEMP}\coreutils-x86_64-pc-windows-msvc\coreutils.exe b2sum -c <name-of-downloaded-build>.iso.b2
```

## GPG signature verification
Download the corresponding `.iso.asc` signature file from the same location as you downloaded the MassOS build. Place the `.iso.asc` file alongside the downloaded `.iso` file. Verify it by using one of the following sets of commands, depending upon your operating system:

### GNU/Linux, macOS, BSD, Unix-like
Open a terminal _in the same directory as the download is located_ and run the following commands:
```
gpg --recv-keys --keyserver keys.openpgp.org 940524EFFC561F9D
gpg --tofu-policy good 940524EFFC561F9D
gpg --trust-model tofu --verify <name-of-downloaded-build>.iso.asc
```
This will download the GPG key that signs MassOS builds, import it, and then verify the detached signature file using it. You may first need to install **GnuPG** from your package manager if the above commands are reported as "not found" or "invalid".

### Windows
You will need to install **GnuPG**, and we recommend using [Gpg4Win](https://www.gpg4win.org/) for this. Head to this link and follow the instructions to download and install GPG on Windows. The installer should automatically add the directory containing the `gpg` program to your PATH. Then, open a PowerShell or command prompt window _in the same directory as the download is located_ and run the following commands:
```
gpg --recv-keys --keyserver keys.openpgp.org 940524EFFC561F9D
gpg --tofu-policy good 940524EFFC561F9D
gpg --trust-model tofu --verify <name-of-downloaded-build>.iso.asc
```
This will download the GPG key that signs MassOS builds, import it, and then verify the detached signature file using it.

# Writing the ISO to a USB flash drive
This section will include a tutorial demonstrating how to create a bootable USB flash drive using the ISO file you have just downloaded. Guides are provided for all major operating systems.

For information about other common tools frequently used to create bootable USB flash drives, and why they are discouraged for use with the MassOS ISO, please see the **Notes on other bootable USB tools and solutions** section below.

## Windows
The **balenaEtcher** utility can be used to write the ISO image to a USB flash drive under Windows. Head to [the balenaEtcher website](https://etcher.balena.io), scroll down to the **Downloads** section, and then select the version for Windows.

![](screenshot-creatingmedia-win1.png)

To install the application, simply open the **EXE** file. You may be prompted to run it as administrator. The application will install and start automatically. To run it on subsequent occasions, it will be in your list of applications in the Windows start menu.

![](screenshot-creatingmedia-win2.png)

First, you must select the downloaded MassOS ISO image (shown by **1**). Then, select the USB flash drive you wish to write the image to (shown by **2**). Finally, confirm the flash by pressing the **Flash!** button (shown by **3**). Note that, after beginning the flash, you may need to approve an administrator prompt - this is normal/expected behaviour.

![](screenshot-creatingmedia-win3.png)

Wait patiently while the flash process completes.

![](screenshot-creatingmedia-win4.png)

After the flash completes, you can close **balenaEtcher** and disconnect the USB flash drive from the computer. It will now be ready to use - so proceed to **Booting the live environment below**.

## macOS
**NOTE:** While the ISO image can be written to a USB flash drive using any Apple Mac computer, MassOS itself can only be installed on **Intel-based** Macs. All Macs released after 2020 use **Apple Silicon** chips instead of Intel, which MassOS is incompatible with. Alternatively, **aarch64** builds of MassOS can still be run with virtualization on Apple Silicon - see [MassOS on Virtual Machines](https://github.com/MassOS-Linux/MassOS/wiki/MassOS-on-Virtual-Machines) for more information.

The **balenaEtcher** utility can be used to write the ISO image to a USB flash drive under macOS. Head to [the balenaEtcher website](https://etcher.balena.io), scroll down to the **Downloads** section, and then select the appropriate version for your Mac.

![](screenshot-creatingmedia-mac1.png)

**NOTE:** We recommend downloading from a browser that **ISN'T** macOS's built-in Safari browser, so as to avoid any possible permission errors when subsequently attempting to install/run the application.

To install the application, open the **DMG** file and drag the application into your applications folder as instructed.

![](screenshot-creatingmedia-mac2.png)

The **balenaEtcher** application will now be in your applications list. Find and open it.

![](screenshot-creatingmedia-mac3.png)

First, you must select the downloaded MassOS ISO image (shown by **1**). Then, select the USB flash drive you wish to write the image to (shown by **2**). Finally, confirm the flash by pressing the **Flash!** button (shown by **3**). Note that, after beginning the flash, you may need to type your user password - this is normal/expected behaviour.

![](screenshot-creatingmedia-mac4.png)

Wait patiently while the flash process completes.

![](screenshot-creatingmedia-mac5.png)

After the flash completes, you can close **balenaEtcher** and disconnect the USB flash drive from the computer. It will now be ready to use - so proceed to **Booting the live environment** below.

## GNU/Linux
As described in the guides for **Windows** and **macOS**, the **balenaEtcher** utility can also be used on **GNU/Linux**, to write an ISO image to a USB flash drive. Head to [the balenaEtcher website](https://etcher.balena.io), scroll down to the **Downloads** section, and then select the Linux version to download.

![](screenshot-creatingmedia-gui1.png)

Extract the contents of the downloaded **ZIP** file. The process to do this may differ depending on the desktop environment and archiving utility your system uses. In this example, right-click context menu is sufficient to extract the contents.

![](screenshot-creatingmedia-gui2.png)

Enter the directory containing the extracted files, and double-click on the file named `balena-etcher` to open the program.

![](screenshot-creatingmedia-gui3.png)

First, you must select the downloaded MassOS ISO image (shown by **1**). Then, select the USB flash drive you wish to write the image to (shown by **2**). Finally, confirm the flash by pressing the **Flash!** button (shown by **3**).

![](screenshot-creatingmedia-gui4.png)

Note that, after beginning the flash, you may need to type your user password - this is normal/expected behaviour.

![](screenshot-creatingmedia-gui5.png)

Wait patiently while the flash process completes.

![](screenshot-creatingmedia-gui6.png)

After the flash completes, you can close **balenaEtcher** and disconnect the USB flash drive from the computer. It will now be ready to use - so proceed to **Booting the live environment** below.

## Notes on other bootable USB tools and solutions

### Rufus
Rufus is a Windows-only program which can be used to write an ISO image to a USB flash drive. While it can be used for MassOS ISO images, you should select **DD Image Mode** as the writing method, when prompted. It is possible to instead use the mode recommended by Rufus (**ISO Image Mode**), but this is a Rufus-specific feature that can, under some specific circumstances, cause issues booting the MassOS live environment. By contrast, **DD Image Mode** is always safe.

The **DD Image Mode** replicates the behaviour of every other recommended flashing program described in the OS-specific guides above, hence why it's always safe to use. The **ISO Image Mode**, on the other hand, tries to set up the bootable USB in such a way that you can continue using the volume as a standard USB flash drive, even after the ISO image has been written. It achieves this by copying the files from the ISO image onto a standard FAT32-formatted partition, and then performing some tweaks to make Legacy BIOS boot work (no tweaks are needed for UEFI as the firmware will natively support booting from FAT32 volumes).

For the longest time, the MassOS ISO images did not boot correctly when written using **ISO Image Mode**. This was caused by our Live CD's boot/kernel parameters being set incorrectly, and was not a bug with Rufus. However, this problem has been fixed as of **MassOS experimental-20250816**, and **ISO Image Mode** has now been tested and works correctly. Nonetheless, there are some considerations to keep in mind when using **ISO Image Mode**:

1. When the drive is writeable and usable as a normal flash drive, even after the MassOS ISO has been written to it, the issue is that you may accidentally delete a file on the drive that is required by the MassOS boot process, which would very likely cause the boot process to fail in an obscure and hard-to-debug way.

2. You may accidentally change the volume label (or Rufus may even do it by itself), which will cause the boot process to fail, as it depends on passing the expected default volume label (`MASSOS_LIVE`) as a boot parameter during the boot process (although Windows may show a longer and more descriptive name, due to reading the `autorun.inf` file, which allows the volume to display in Windows explorer with a name that differs to what it actually is).

Therefore, use Rufus with caution, and preferably choose the **DD Image Mode** where possible. If you do use **ISO Image Mode**, be careful not to delete any files that are needed for the Live CD boot process, and do not change the volume label directly (you can, however, modify the `autorun.inf` file, which Windows uses to display a friendly name in Windows explorer that can differ from the "real" label of the volume itself).

### Ventoy
Ventoy is a solution to allow a single USB flash drive to contain multiple bootable ISO images. It has historically been known to cause issues booting the MassOS live environment, however newer MassOS builds have workarounds in place to fix Ventoy compatibility. Nonetheless, there are still specific requirements you must be aware of, and comply with, when using Ventoy to boot a MassOS ISO:

1. You must copy the MassOS ISO directly to the **top-level (root) directory** of the Ventoy partition. You must **NOT** put it in a sub-directory.

2. You must **NOT** change the file name of the ISO file. The file name must be kept exactly as it was when you initially downloaded the ISO file. For example: `massos-<VERSION>-livecd-x86_64-<VARIANT>.iso` (obviously `<VERSION>` and `<VARIANT>` are placeholders here).

Breaking either of the above two requirements will very likely cause the MassOS live environment to fail to boot under Ventoy. Therefore, you should use Ventoy with caution, and if you are at all in doubt, please consider instead using the OS-specific methods described above to directly write the MassOS ISO image to the USB flash drive.

If you want to use MassOS under Ventoy with UEFI secure boot enabled, you must ensure the Ventoy installation on the drive was configured with secure boot support. This can be done using the drop-down menus found in the Ventoy installation program. Despite the fact that Ventoy itself uses a Microsoft-signed shim bootloader, you will still need to import the MassOS secure boot certificate into your firmware, as described in [UEFI Secure Boot](https://github.com/MassOS-Linux/MassOS/wiki/UEFI-Secure-Boot), in order to be able to successfully boot the MassOS live environment under UEFI secure boot. This is because, from the firmware's perspective, Ventoy's secure boot support is unrelated to MassOS's secure boot support.

# Booting the live environment
You'll need to restart your computer to be able to boot from your USB flash drive. To boot from the flash drive, you normally have to press a special key during startup (when you see the BIOS logo). This could be any of the following: Escape, F1, F2, F9, F10, F11, F12. If you are unsure, consult the manual for your system. If done successfully, MassOS will either immediatey start up from your USB flash drive, or the system will show a boot menu allowing you to boot from the flash drive.

**NOTE:** If you are using UEFI and the boot fails with a **Secure Boot Violation** or **Security Violation** error, then you will need to either disable secure boot in your system's firmware settings, or import the MassOS secure boot key into your firmware, if supported. Please see [UEFI Secure Boot](https://github.com/MassOS-Linux/MassOS/wiki/UEFI-Secure-Boot) for more information on this, and instructions on how to do this process.

You should be shown a bootloader menu with several different boot options for MassOS. In most cases, you will want the first entry, labelled **MassOS (VERSION) LIVE**. However, you may want one of the other entries, depending on your system configuration:

- **RAM (copy-to-RAM)** - Choose this option if your machine has **4GB or more system RAM**, and you are willing to wait several minutes for the live environment to boot up. This allows the live environment to be copied to the system RAM and therefore run entirely from it, thus allowing you to disconnect the USB flash drive after the system has booted, and all programs (including the installer) will still work properly. By contrast, if you use the default option, which doesn't copy to RAM, then the bootup time is shorter, but you must keep the USB flash drive connected to the system for the entire duration of you being booted into the live environment, including when running the installer. If your system is capable of using this option, and you are patient enough to wait out the prolonged boot time, then we recommend it.
- **nomodeset (fallback graphics)** - This is a debugging option, useful only if you encouter a black screen after startup of the live environment, indicating your GPU is unsupported by MassOS. This will force the system to disable all graphics acceleration and rely only on a basic framebuffer driver which should be able to output video on any GPU, even unsupported ones. This option is equivalent to simply adding the kernel command-line parameter `nomodeset`.
- **RAM + nomodeset** - This should be self-explanatory - it is a combination of the previous two options.

All the other options are not used to boot the MassOS Live CD - rather, they are general useful options to have on a bootable USB flash drive for a variety of purposes unrelated to MassOS. The MassOS Live CD includes them with the goal of providing convenience.

![](screenshot-livecdbootloader.png)

After the live system has booted, you'll be shown a welcome screen like this:

![](screenshot-welcome.png)

This shows some of the key features in MassOS and how to navigate the OS.

You may freely use the live system to try out MassOS and see if it is right for you before you decide to install it. You do not need to proceed with the installation, as described below, until you are ready and willing to.

# Starting the installation.

1. Launch the installation program found on the desktop to begin the installation of MassOS. If you get any sort of "Untrusted Executable" warning, simply select "Mark Executable" or "Launch Anyway" and continue.

![](screenshot-installer-desktop-icon.png)

![](screenshot-installer-untrusted.png)

2. Choose "Install" to start the installation.

![](screenshot-installer-main-menu.png)

3. Proceed through the setup pages, where you will be prompted to select your desired locale, keymap, timezone, username, password and system hostname. You can use this as an opportunity to customise the system to your needs.

![](screenshot-installer-locale-select.png)

![](screenshot-installer-timezone-select.png)

4. Choose which disk you want to use for the installation. It must differ from the USB flash drive you used to create the bootable live environment.

![](screenshot-installer-disk-select.png)

5. Choose how you want to set up the disk. Option 1 will erase the whole disk and install MassOS. Option 2 will let you choose a partition to install MassOS on (for dual-booting). Option 3 will let you manually create and modify partitions. If you choose option 2, you will be shown a list of the partitions already on the disk, and prompted to select the one you wish to use for the installation of MassOS.

![](screenshot-installer-disk-setup.png)

6. You may be asked whether or not you wish to use the btrfs filesystem instead of ext4. Unless you know of a reason why you don't want that, you should answer "Yes" here.

![](screenshot-installer-disk-setup-2.png)

7. You will be asked whether or not you want a swap space to be added. Swap functions as an emergency RAM backup on the disk in case the system runs out of memory. It is NOT a RAM substitute. If you have 8GB or less system RAM, or you intend to run memory-heavy applications, then swap is advisable. If you are highly memory-constrained and have less than 4GB of RAM, you are strongly recommended to make use of swap space. Otherwise, you may not need it.

![](screenshot-installer-disk-setup-3.png)

8. You will be given a final confirmation warning before the disk is erased and partitioned. Answer "Yes" to continue.

![](screenshot-installer-disk-setup-4.png)

9. You will be asked whether or not you wish to enable disk encryption for the installation using LUKS. An overview of the advantages and disadvantages of disk encryption can be found [here](https://go.dmassey.net/of5). Answering "Yes" will prompt you to enter a passphrase which will later need to be entered on every boot. If you are unsure (and want to keep things simple), answer "No" here.

10. The installation will now start. Depending on how powerful your machine is, it could take anywhere from 30 seconds to several minutes. Please be patient, and do NOT close the dialog box during this process!

![](screenshot-installer-progress.png)

11. After the installation completes, the system will be automatically configured as necessary. This may take a while. An initramfs also has to be generated during this stage, which is required to boot the system. So be patient while this takes place, and again, do NOT close the dialog box! Also be aware that it is normal for the progress bar to remain at 0% and not make any visual progress. This is normal behaviour, due to the fact that it is not possible to capture a progress report of this stage. So again, just be patient.

![](screenshot-installer-initramfs.png)

12. If your system is booted in UEFI mode, you will be asked whether you are installing MassOS to an internal or a removable disk. Unless you are making a portable installation on a removable drive, you should select the "Internal" option, which is the default. For more information about this, as well as the rationale behind why this option is included in the installer, please read [this section in the osinstallgui FAQ](https://github.com/DanielMYT/osinstallgui/blob/main/FAQ.md#why-am-i-asked-about-installing-grub-in-internal-or-removable-mode).

![](screenshot-installer-bootloader.png)

13. After completing the installation, this message will be shown, and you will be given the option to either shut down the system now, to allow you to boot into your new installation immediately, or continue testing the live environment before rebooting into your new installation.

![](screenshot-installer-finished.png)

Remember that you must unplug the USB flash drive before attempting to boot the system again, so as to ensure you boot into your new installation, instead of accidentally restarting the live environment.

# What next?
For general information on how to make the most out of your new installation, have a look at [Post Installation](https://github.com/MassOS-Linux/MassOS/wiki/Post-Installation). It contains information on how to do things like install software, customise your desktop, amongst other useful tips.
