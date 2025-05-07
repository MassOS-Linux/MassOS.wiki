# MassOS on Virtual Machines
This article discusses, and aims to clarify, everything related to running MassOS on virtual machines (VMs), using examples of well-known virtualization software.

# Virtualization Software Support
This table shows the current level of support MassOS has for particular VM software. It can be used as an indicator of how well MassOS runs as a guest operating system, as well as how easy it is to install and set up MassOS.

Please note that the support level applies to the latest version/build of MassOS at the time of writing. The support level may differ for older releases, so you should always use the newest available version of MassOS where possible.

| Software | Support Level | Installation Difficulty | Post-Installation Setup | Remarks |
|---|---|---|---|---|
| VMware | ✅ Fully Supported | ⚠️ Medium | ✅ Not Required | The installation process, described in detail in the **Installing MassOS on VMware** section below, is slightly more involved than we would like, as it requires using the advanced setup mode to workaround the issue of VMware incorrectly detecting the OS type from the MassOS ISO image. However, all the necessary software to allow advanced interactions with the guest system, including **open-vm-tools** and **xf86-video-vmware**, is pre-installed on MassOS, which means no further setup is required after MassOS is installed. |
| VirtualBox | ✅ Fully Supported | ✅ Easy | ⚠️ Required | The installation process itself is fairly straightforward. However, the VirtualBox Guest Additions (GAs) are not pre-installed on MassOS, and therefore must be installed manually to enable advanced functionality and interaction between the host and the guest system. The process for installing the GAs is described, along with the main installation guide, in the **Installing MassOS on VirtualBox** section below. |
| QEMU/KVM | ⚠️ Possibly Supported | ❌ No Guide Available | ⚠️ Possibly Required | No official guide is currently available for installing and configuring MassOS as a guest under QEMU/KVM. Some software aiming to support host-guest interaction features is pre-installed on MassOS, such as **qemu-guest-agent** and **spice-vdagent**, but it has received little (if any) official testing from the MassOS developers. We therefore strongly recommend using **VMware** or **VirtualBox** instead, if at all possible. If you are a developer or someone who is experienced with QEMU/KVM who may be able to help improve the support MassOS has (or write documentation on how to install and set up MassOS under a QEMU/KVM guest), we welcome any contributions you can make. |

# Installing MassOS on VMware
These instructions assume you already have VMware installed and set up on your system. If you don't, it can be downloaded from your Broadcom account portal for all platforms. For Linux hosts, including MassOS, you can simply download [this package](https://softwareupdate-prod.broadcom.com/cds/vmw-desktop/ws/17.6.3/24583834/linux/core/VMware-Workstation-17.6.3-24583834.x86_64.bundle.tar), extract the tarball, and then run the bundle file as an executable.

These instructions also assume you are using **VMware Workstation** (which is now free to use without a paid license as of Broadcom's acquisition of VMware); the procedure may differ slightly for **VMware Player**.

From the VMware dashboard, select **File** from the top bar, and then select **New Virtual Machine**. Use the **Custom (advanced)** option for creating the virtual machine, since the default option may incorrectly detect the OS from the ISO, and therefore misconfigure the VM's settings.

![](screenshot-vmw1.png)

When asked about hardware compatibility, leave this option as the default.

![](screenshot-vmw2.png)

Do NOT select the ISO image here. If you do so, VMware will incorrectly detect the OS as Fedora, and may misconfigure the VM's settings. Instead, select **I will install the operating system later**, and we will specify the MassOS ISO image later.

![](screenshot-vmw3.png)

Set the OS to **Linux**, and the version to **Other Linux 6.x kernel 64-bit**.

![](screenshot-vmw4.png)

Name the virtual machine something memorable of your choice.

![](screenshot-vmw5.png)

On the next few pages, you will be asked to set the amount of resources the VM has. For the processor configuration, ensure you set the **Number of processors** to **1**. As for the **Number of cores per processor**, we recommend allocating at least **2**, however the maximum amount you can allocate will depend on the number of threads your CPU has. For the memory selection, although MassOS is lightweight, we'd recommend allocating **4GB** if possible, or **2GB** at a bare minimum, depending on how much RAM your system has.

![](screenshot-vmw6.png)

![](screenshot-vmw7.png)

For the next two pages, leave the settings as their defaults.

![](screenshot-vmw8.png)

![](screenshot-vmw9.png)

When asked to select the disk type, ensure you change the selection to **SATA**. Despite SCSI being VMware's recommendation, it is not recommended for MassOS. Instead, SATA is known to have better compatibility.

![](screenshot-vmw10.png)

You will then be given a few screens prompting you to create a virtual hard disk for the machine. We'd recommend allocating no less than **16GB**, but again, the maximum you can allocate will depend on how much free disk space you have on your host machine. You can safely ignore all other options on these pages.

![](screenshot-vmw11.png)

![](screenshot-vmw12.png)

Finally, before confirming creation of the VM, there are a couple of options that need to be changed. Choose **Customize Hardware** here.

![](screenshot-vmw13.png)

The first option you want to change is in the **New CD/DVD (SATA)** tab. Ensure you change the selection to **Use ISO image**, and you can now select the MassOS ISO image which we deferred doing earlier. The second option to change is in the **Display** tab. While not strictly mandatory, it  is strongly recommended to check the **Accelerate 3D graphics** option, and change the **Graphics Memory** size to either **512MB** or **1GB**, depending on how much RAM you allocated to the VM previously. If you allocated more RAM, then you can increase this, but VMware's default of **8GB** is too much in almost all cases. If you don't have a supported GPU for this feature, then you may instead ignore the option.

![](screenshot-vmw14.png)

![](screenshot-vmw15.png)

Now close this settings page and finish the VM creation. Before starting up the VM, there is one more setting to change. Ensure the newly created VM is selected, and then choose **Edit virtual machine settings**.

![](screenshot-vmw16.png)

Switch to the **Options** tab at the top, then go all the way down to **Advanced** at the bottom, and change the **Firmware type** to **UEFI**. This will ensure the best compatibility with MassOS.

![](screenshot-vmw17.png)

Save and exit the settings page, and then start up the VM. Select the default/top option to boot into the MassOS Live CD.

![](screenshot-vmw18.png)

Now proceed with the installation of MassOS as you normally would, as described in [Installing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Installing-MassOS). Once you've finished the installation and restarted the VM into the new installation, you will be good to go. No further setup will be needed, as MassOS has all the necessary software to support host-guest interaction features pre-installed. This means that adaptive resolution, shared clipboard, shared folders, and more, should be ready to go right out of the box. You can enter full screen mode in the VM by pressing the **Enter full screen mode** button at the top of the screen. The resolution of the VM should automatically adjust to fill your screen, for a fully immersive experience.

# Installing MassOS on VirtualBox
These instructions assume you already have VirtualBox installed and set up on your system. If you don't, please download the appropriate version for your OS from the [VirtualBox downloads page](https://www.virtualbox.org/wiki/Downloads). VirtualBox can be installed on a MassOS host system by choosing "Linux Distributions" followed by "All Distributions". This will download a universal `.run` installer, which can be executed from a terminal to install VirtualBox.

From the VirtualBox main menu, select **New** to create a new VM. Name it something memorable of your choice, and select the MassOS ISO image you downloaded. Note that VirtualBox will be unable to detect MassOS as a known distro, so you will therefore be required to manually select the OS type. Ensure you choose **Linux**, then **Linux 2.6**, then **Linux 2.6 / 3.x / 4.x / 5.x (64-bit)**.

![](screenshot-vbox1.png)

On the next page, you can customise the amount of resources the VM has. While MassOS is lightweight, we recommend allocating **4GB** if possible, or **2GB** at a bare minimum. We also recommend allocating at least **2** processors - the maximum amount you can allocate will depend on how many threads your CPU has. Most importantly, you should check the box which says **Enable EFI (special OSes only)**, since it will generally provide better compatibility with MassOS, and use a higher internal resolution by default.

![](screenshot-vbox2.png)

Following this, you will be prompted to create a virtual hard disk for the machine. We'd recommend allocating no less than **16GB**, but again, the maximum you can allocate will depend on how much free disk space you have on your host machine. You can safely ignore all other options on this page.

![](screenshot-vbox3.png)

Before starting up the virtual machine for the first time, there is one more setting we need to change, which wasn't given as an option during the VM creation process. Press the **Settings** button near the top of the VirtualBox window, and switch from **Basic** to **Expert** mode from the top of the page. Now select the **Display** category from the sidebar. Now you should check the box labelled **Enable 3D acceleration**, and then increase the **Video Memory** size to the maximum supported amount (normally **256MB**, but may be **128MB** on some systems). Then press the **OK** button at the bottom of the screen to return to the VirtualBox dashboard.

![](screenshot-vbox4.png)

Start up the virtual machine and select the top/default boot option to boot the MassOS Live CD.

![](screenshot-vbox5.png)

Now proceed with the installation of MassOS as you normally would, as described in [Installing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Installing-MassOS). Once you've finished the installation and restarted the VM into the new installation, some additional manual setup is needed to install the VirtualBox Guest Additions (GAs), which provide support for all host-guest interaction features, including shared folders, shared clipboard, adaptive resolution, and more.

First, you need to eject the MassOS Live CD from the VM's virtual disc drive, if it is still inserted from when you installed the OS in the VM. Do this by accessing **Devices** from the top bar, followed by **Optical Drives**, and then select **Remove Disk From Virtual Drive**. If it gives you any warning about being unable to eject the disc, you can safely select **Force Unmount**.

![](screenshot-vbox6.png)

Now insert the Guest Additions ISO, by accessing **Devices** again from the top bar, and then selecting **Insert Guest Additions CD image**.

![](screenshot-vbox7.png)

The Guest Additions virtual disc should now appear on your desktop. Double click it to mount the disc and open it in the file manager.

![](screenshot-vbox8.png)

Right-click inside the folder, and then select **Open Terminal Here**.

![](screenshot-vbox9.png)

Run the following command in the terminal:
```
sudo ./VBoxLinuxAdditions.run
```
Enter the password for your user account if prompted.

![](screenshot-vbox10.png)

Once the installation of the Guest Additions is complete, the command execution will finish and the message will inform you of this.

![](screenshot-vbox11.png)

You must now reboot the virtual machine (you can do this simply by typing `systemctl reboot` in the terminal, or alternatively use the graphical user interface to restart the system as normal). After doing so, all host-guest interaction features should be functional. You can make the VM full screen by pressing **RightControl+F**, and the resolution of the VM should automatically adjust to fill your screen, for a fully immersive experience.
