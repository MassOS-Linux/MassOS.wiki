# About MassOS
MassOS is an independent GNU/Linux operating system for laptops and desktops which is designed to be minimal and lightweight, without compromising on features.

MassOS, by default, uses a themed Xfce desktop environment, which allows it to be light on system resources while still being visually appealing and fully functional.

Unlike the vast majority of GNU/Linux distributions out there, MassOS is **completely independent** and **built from scratch**. This means it is free from being tied down to the workings and practises of existing distributions, and doesn't have to rely on other distributions to be able to provide and support newer versions of the most widely-used software on GNU/Linux systems. MassOS aims to provide the latest and greatest versions of software, while remaining as close to upstream as possible (avoiding heavy use of downstream patches except where absolutely necessary).

MassOS is also designed to be as easy and intuitive as possible to use and get familiar with, while still also providing flexibility and hackability for more experienced users of GNU/Linux operating systems. The MassOS project is also highly community-driven, and very open and welcoming to contributions.

MassOS is easy to get started with. As should be familiar to users who have tried other distributions in the past, MassOS is primarily distributed and installed from live ISO images. These images can be written to removable media devices, such as USB flash drives, and booted on any computer. This allows MassOS to be tested out in a safe environment, before the decision is made to install it or not. If a full installation is desired, a [graphical installation program](https://github.com/DanielMYT/osinstallgui) is included on the live ISO image, which guides the user through the installation process, including choosing the disk to install to, as well as customising the installation as desired. The installation process is incredibly fast due to the efficiency and low footprint of the installation program.

See [Installing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Installing-MassOS) for detailed information and instructions on how to try out MassOS and install it onto your computer. You can view the release notes for, and download the latest release of MassOS from the [Releases Page](https://github.com/MassOS-Linux/MassOS/releases).

**NOTE:** MassOS development was ceased as of **2023-01-01**, and was picked up and moved into an experimental development stage as of **2025-01-01**. The last stable release of MassOS before discontinuation was **2022.10**, however this version is now extremely outdated, and is likely filled with security holes (it may also not support newer hardware, particularly GPUs). However, some newer builds based on the recently resumed experimental development, are now made available on [this web server](https://dmassey.net/files/massos-experimental-builds/). **We recommend using these if possible.** You should also read the notes in the [changelog.md](https://github.com/MassOS-Linux/MassOS/blob/development/changelog.md) document in the main MassOS repository, which describes all the differences to be aware of compared to the older versions.

![](screenshot-massos-desktop.png)

![](screenshot-massos-desktop-gnome.png)

# Architecture Support
MassOS primarily targets the **x86_64** (also known as **AMD64**, **x64** and **EM64T**) architecture, which is used by almost all PCs, laptops, 2-in-1s, tablets and gaming handhelds with Intel/AMD CPUs from the last ~15 years. MassOS aims for maximum compatibility for both old and new **x86_64** systems alike.

MassOS has very-early-in-development and highly-experimental support for the **aarch64** (also known as **ARM64**) architecture. For more information, please see [Architecture Support](https://github.com/MassOS-Linux/MassOS/wiki/Architecture-Support).

The MassOS Project does not support, and has no intent on supporting, legacy 32-bit architectures.

# MassOS Naming
For reference, and not a hard rule, but we would still appreciate you follow this if possible.

## Correct Names
- MassOS
- MassOS Linux
- MassOS GNU/Linux
- MassOS GNU+Linux

## Incorrect names
- Mass
- Mass OS
- Mass-OS

## Notes
- All of "Linux" and "GNU/Linux", "GNU+Linux" or neither, are acceptable appendages. The MassOS developers use no appendage for most contexts, and only use "GNU/Linux" when introducing the project, etc.
  - The GitHub organisation is named "MassOS-Linux" because at the time no better solution was found. In retrospect, maybe we could've used something like "Project" instead, but it doesn't really matter anyway.
- The names are case-insensitive for contexts like online messages, but please don't use something stupid like reversed capitalization or alternating uppercase and lowercase characters.
- Although "MassOS" is not trademarked, changing the name is highly recommended for non-trivial forks/modifications, so as to avoid any possible GPL violations along the lines of misrepresentation, and the like.
  - "Linux" is a registered trademark of Linus Torvalds. The MassOS Project combines the name with "GNU", as part of the naming scheme [recommended by the Free Software Foundation](https://www.gnu.org/gnu/gnu-linux-faq.html).
