# Building MassOS
This guide shows you how to use the scripts in this repo to compile MassOS from source.

This guide is aimed at **developers** (see below). Most users won't want to compile MassOS themselves. If you aren't a developer and want to install MassOS normally, look at [Installing MassOS](https://github.com/MassOS-Linux/MassOS/wiki/Installing-MassOS).

# VERY IMPORTANT notices for building MassOS

Please read all of these **carefully** before settling on the decision to compile MassOS:

- Building MassOS takes a **very long time**, and the speed will vary massively depending on your CPU. The fastest CPUs will take a few hours to compile MassOS, however the build could take **multiple days** on slower systems. The MassOS developers do NOT recommend building on a CPU with fewer than **12 cores** (or **8 cores with hyperthreading**), due to the fact that large packages in the build system are heavily optimized for CPUs with many cores and will be significantly slowed down on weaker CPUs. Furthermore, any CPU older than around **5 years** is not recommended for use, as older CPUs tend to be (noticeably) slowed down by requiring software-level mitigations for security vulnerabilities which are already fixed at the hardware-level on newer CPU. 

- The minimum amount of RAM required to compile MassOS is _either_ **24GB**, _or_ **twice as many gigabytes as the number of CPU threads**, whichever is _higher_. Run `free -h` if you are unsure how much RAM you have, and `nproc` if you are unsure how many CPU threads you have. No support will be provided for systems which encounter out-of-memory errors/crashes, as this simply indicates that more RAM is required. Swap space is not a RAM alternative, but is nonetheless still recommended to have for emergency backup purposes.

- The build requires **at least 30GB** of free disk space. Even though the final produced build is much smaller, the build process itself can take up a large amount of space. It is also strongly recommended to compile on an **NVMe SSD**, so as to avoid potential storage-based bottlenecks.

- The second and third parts of the build (Stage 2 and Stage 3) must be run with **root access**, due to the fact that they make use of a chroot environment with mounted virtual filesystems. No alternatives are currently supported.

- MassOS can be built for both **x86_64** and **aarch64**, the latter of which is in early development and only recommended for experienced builders. It is also only possible to compile MassOS for the architecture which matches the host system; cross-compiling is not supported.

- MassOS must be built from an existing GNU/Linux system. Although the build process is heavily bootstrap-based, we **strongly** recommend building from an existing installation of MassOS itself to keep the system robust and ensure there will not be any influence from a non-MassOS distribution. Additionally, MassOS contains all the necessary dependencies included for bootstrapping in Stage 1, as well as running the Live CD creation script afterwards, so no additional dependencies will have to be manually installed. While it should, theoretically, be possible to build from any modern distro, we require that all [official release builds](https://github.com/MassOS-Linux/MassOS/releases) are built from MassOS - more about this requirement can be seen below. Please note that if you choose to build from a non-MassOS distribution, it must be a very recent and up-to-date distribution (for example, the latest interim/non-LTS release of Ubuntu). The system must also be running a Linux kernel version of **5.10** or higher (run `uname -r` if you are unsure which kernel version you are running).

**NOTE 1:** At the time of writing, official builds of MassOS, produced by the MassOS developers, are being compiled on a system with an **AMD Ryzen 9 9950X** CPU. These builds complete in approximately two hours. Compatibility with older CPUs is **NOT** impacted by the age of the CPU used to compile the build, nor which manufacturer the CPU is from (i.e., Intel or AMD). **aarch64** builds are currently being compiled with a **Qualcomm Snapdragon X Elite X1E-78-100** CPU, and complete in approximately five hours. The latter is a temporary measure, until more powerful consumer-grade ARM hardware becomes available, affordable, and supported by the upstream Linux kernel.

**NOTE 2:** The system's graphics processor (GPU) has no influence on the speed of the build, as the build runs entirely on the CPU. However, if your terminal is unable to keep up with the speed of screen output produced from the build system (e.g., when the package currently being built is producing an abhorrent number of compiler warnings), artificial slowdowns may occur. This may happen when building from a non-graphical terminal (i.e., a tty). Therefore, using a terminal emulator program from a graphical environment is strongly recommended.

**NOTE 3:** Your CPU may be limited by default in order save power. If you are using a distribution that makes use of **power-profiles-daemon** (MassOS included), it is strongly recommended that you ensure the power profile is set to `performance`. You can do this with the following command (some graphical desktop environments also expose options to change this):
```
powerprofilesctl set performance
```
Furthermore, if you are building on a laptop, you should ensure the device is plugged in to AC power at all times. The firmwares of some laptops may ignore operating system settings and throttle performance when running on battery regardless of whether you want that or not.

## Tested CPUs
This table lists various CPUs, and how long the **Stage 2** build process took to complete based on the latest development branch sources as of **2025-06-01**. Unless otherwise stated, all builds used an up-to-date MassOS (Xfce) installation with the power mode in **power-profiles-daemon** set to `performance` (see above), and no other applications being used during the build (the machine is left alone the entire time).

| CPU | System Model | RAM | Storage | Stage 2 Build Time | Additional Notes |
|---|---|---|---|---|---|
| Intel Core i7-7700 (4.2 GHz, 8 threads) | HP EliteDesk 800 G3 DM 65W | 16GB (2*8GB) DDR4-2400MT/s | Micron 2400 (NVMe SSD) | **8 Hours, 43 Minutes** | N/A |
| AMD Ryzen 9 7940HS (5.2 GHz, 16 threads) | GEEKOM AE7 | 32GB (2*16GB) DDR5-5600MT/s | Kingston OM8PGP4 (NVMe SSD) | **4 Hours, 37 Minutes** | N/A |
| AMD Ryzen 9 7900X (5.6 GHz, 24 threads) | ASUS ROG Strix X670E-A Gaming WiFi | 96GB (2*48GB) DDR5-6000MT/s | Seagate Firecuda 530 (NVMe SSD) | **3 Hours, 4 Minutes** | N/A |
| AMD Ryzen 9 9950X (5.7 GHz, 32 threads) | ASUS ROG Strix X670E-A Gaming WiFi | 96GB (2*48GB) DDR5-6000MT/s | Seagate Firecuda 530 (NVme SSD) | **2 Hours, 5 Minutes** | N/A |

# How to build MassOS
Now you've read the above notices and are fully aware of what you're getting yourself into, you can proceed with building MassOS.

## Clone the repo
In order to build MassOS, you will first need to clone the GitHub repository locally. To do so, run the following commands:
```
git clone --recursive https://github.com/MassOS-Linux/MassOS
cd MassOS
```
This will checkout the current development version of MassOS. Note that, since it is in development, the build is not guaranteed to successfully complete and may exit unsuccessfully. If this occurs, please [open an issue](https://github.com/MassOS-Linux/MassOS/issues/new?template=bug_report.yml) to report the problem.

During the experimental phase of MassOS, it is not currently possible to build stable releases. But a build is made for most commits which are pushed to the development branch, so your build should succeed.

## Prepare secure boot keys
MassOS has recently added support for secure boot. A requirement of this is that each build of MassOS must be able to use a secure boot key/certificate set for signing EFI binaries, the kernel, and the kernel modules which are part of the build.

The official MassOS key is not made public for use by custom builders, but you can generate your own key set by running the following command (this requires the `efitools` package to be installed on your host system - it is included out of the box on MassOS but likely isn't on other distributions):
```
./generate-sb-keys.sh
```
This script will prompt you to enter your desired **CN (Common Name)** for the secure boot key set. You can enter whatever you want, but we recommend making it descriptive, for example: **John Smith Secure Boot Key**.

The newly key set will be placed to the `keys/secureboot/` directory of the MassOS source tree. You can save this somewhere else, so as to be able to re-use it for future builds. But **DO NOT SHARE IT**, as it contains the private signing key (`db.key`), which should never be shared with anyone. If you do want to share your secure boot signing certificates, so that users can more easily import your certificate into their UEFI firmware, then you can share all the other `db.*` files, but **DO NOT SHARE** the `db.key` file. The purpose of each `db.*` file is described in `keys/README.md` in the MassOS source tree. The certificate files, which can be shared publicly, will be embedded in the final built system (at `/usr/share/massos/certs/secureboot/`), and will be embedded in the bootable section of the Live ISO image if you create one, so that users can directly import it into their firmware from their bootable USB flash drive.

If you want to utilize secure boot with MassOS on your own computer, or simply want to learn more about how MassOS implements secure boot support from the perspective of end-users, then please read the article named [UEFI Secure Boot](https://github.com/MassOS-Linux/MassOS/wiki/UEFI-Secure-Boot). You may also be interested in [taking control of your PC's secure boot environment](https://github.com/DanielMYT/secureboot-scripts).

## Retrieve the sources
Before you can begin the compiling process of MassOS, you must first download the source tarballs of all the software which make up the MassOS system. Fortunately, this command will automatically download them all for you:
```
./retrieve-sources.sh
```
**NOTE:** Ensure everything downloaded successfully. If the final message says something along the lines of "Some downloads may have failed", then you MUST NOT continue until all the downloads were successful. You can re-run the retrieve-sources.sh script to retry the download of the missing files (it won't re-download anything already successfully downloaded). Sometimes a download fails because the server hosting the source tarball is down, or it used to provide the file but has now decided to stop providing it for some reason. In this case, you will need to edit the offending URL in the `source-urls` file to a mirror which also hosts the same file.

Optionally, you can verify the integrity of the downloaded sources by running the following command:
```
./verify-sources.sh
```

## Build the temporary bootstrap system
The first part of the build process involves using the host system to build a temporary bootstrap toolchain, including a compiler, linker, and C library. This has to be done on the host system since a compiler can only be compiled using an existing compiler. This is also the reason why building from MassOS as the host system is strongly encouraged, even though the bootstrap process should eliminate as much influence from the host system as possible. Build the bootstrap system by running the following command:
```
./stage1.sh
```

## Build the full core MassOS system
Now the temporary tools have successfully been built, you can proceed with building the full MassOS system. This must be run as root since it makes use of a chroot environment with mounted virtual filesystems. Also, be aware that this is the part which takes the longest:
```
sudo ./stage2.sh
```
If, for some reason, the build fails and exits unsuccessfully, all is not lost. The MassOS build system has a "resume" functionality for Stage 2 and Stage 3. To use it, you will first need to inspect the build output to determine which point your build failed at. Once you have determined this, you must edit the `build-system.sh` script at the location `massos-rootfs/sources/build-system.sh` (**not** the one at the top level of the MassOS source tree, unless you are fixing a failure caused by it). Once you've edited it, remove lines 26 up to where the failure occurred. You can automate this with the command `sed -i 26,XXXd massos-rootfs/sources/build-system.sh`, where `XXX` gets replaced with the line number you are removing up to. Then, attempt to resume the build by running the following command:
```
sudo ./stage2-resume-failed.sh CONFIRM_STAGE2_RESUME=YES
```
If all goes well, the build should then pick up from where it left off and continue until it finishes successfully. Note that, however, in some cases, the failure could be caused by a broken dependency chain earlier in the build system, and in this case, it may be more advisable to restart the entire build process from the beginning (after fixing the problem, of course), by removing the `massos-rootfs` directory.

## Build the desktop environment
Once the core system is built, you can compile a desktop environment and finish the build. You once again have to run this as root, replacing `<desktop>` with a desktop environment in the `stage3` folder (see `stage3/README` for more details). Use `nodesktop` if you want a command-line only build.
```
sudo ./stage3.sh <desktop>
```
For example, for Xfce:
```
sudo ./stage3.sh xfce
```
The same rule for resuming a failed build applies here as it did for Stage 2; the script is named `stage3-resume-failed.sh`.

## Finishing up
When the MassOS system is completely build and finished, an output tarball labelled `massos-<VERSION>-rootfs-<ARCHITECTURE>-<DESKTOP>.tar.xz` will be created. As of the latest upstream commit, it should no longer be needed to manually change ownership back to your unprivileged user (as the build scripts will try to do it automatically), but if it fails for some reason (i.e., outputs `chmod` errors at the end of stage 3), then you could manually change ownership using the following command:
```
sudo chown $(whoami):$(whoami) massos-*.tar.zst{,.b2}
```

## Live CD ISO image
To create a Live CD ISO image for the build, run the following command, replacing `<rootfs-filename>` with the full name of the rootfs tarball:
```
sudo ./create-livecd.sh <rootfs-filename>.tar.zst
```
As with the main rootfs, the produced ISO file should automatically have its ownership changed back to your unprivileged user by the `create-livecd.sh` script. However, if it fails for some reason, you can again change it back manually:
```
sudo chown $(whoami):$(whoami) massos-*.iso{,.b2}
```

## Sign your build with GPG
The build system produces Blake-2 checksum files for newly produced builds automatically. These can be used to verify the integrity of the files, however, you can optionally add an additional method of verifying integrity, by signing the build with your GPG key. This guide assumes you already have a GPG signing key pair - if you don't, you can generate one by using the command `gpg --full-gen-key`, and following the prompts (you can use the default answers to most questions - but we'd recommend setting the validity period for your key as no more than 5 years). When you have a GPG key pair set up and ready to go, you can generate a GPG signature for both your rootfs image and your Live CD ISO image, via the following commands:
```sh
# For rootfs tarball.
gpg --detach-sign --armor <rootfs-filename>.tar.zst
# For Live CD ISO image.
gpg --detach-sign --armor <livecd-filename>.iso
```
Both the above commands will produce corresponding `.asc` files, which contain the detached signature encoded in base64. Distribute these files along with your builds themselves and the checksum files. Make sure that you inform the users of your builds which key you have used to sign the builds and how they can obtain it (the internet contains guides on how to export your public key and/or upload it to a key server - it's not difficult).
