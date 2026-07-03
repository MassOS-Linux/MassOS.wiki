# Post-Installation Guide
This article aims to give you some information on what to do after installing MassOS and how to make the most out of your new system.

# Installing Software
There are multiple ways you can install software on MassOS. Some of these are described in this article.

## Flatpak
Flatpak is a universal package manager designed for distributing desktop applications across a wide variety of GNU/Linux distributions. It is installed and configured with the [Flathub](https://flathub.org) repository by default on MassOS, making it the most convenient way to get new apps.

You can install Flatpak apps graphically, using the **Software** program on MassOS, as well as via the command-line.

### Graphically installing Flatpak apps
The software center on MassOS, **GNOME Software**, can be launched from the applications menu, or from the panel at the bottom of the screen:

![](screenshot-software1.png)

On the first launch, it may take a few seconds to download application data. Once open, the front page of the store contains some recommended apps. You can browse through the categories, or click the search button at the top left hand corner:

![](screenshot-software2.png)

For example: To install LibreOffice, we will search for it:

![](screenshot-software3.png)

Now click "Install" and wait patiently. When the app is installed, it will be available from your apps list. You can also launch it by clicking the "Launch" button in the software center.

![](screenshot-software4.png)

### Installing Flatpak apps from the terminal
You can also install Flatpak apps from the terminal.

Press Control+Alt+T to open a terminal, or find the terminal in your apps list.

You can type the following command to install Flatpak software:
```
flatpak install <name of package>
```

For example, to install LibreOffice:
```
flatpak install org.libreoffice.LibreOffice
```

To search for software, replace `install` with `search`:
```
flatpak search <search term>
```

To list installed software:
```
flatpak list
```

To update all your installed Flatpak apps:
```
flatpak update
```

## AppImages
AppImages are Linux apps which bundle all their dependencies into a single portable executable which can be run from almost anywhere.

Many popular projects including Kdenlive and Krita provide AppImages on their download pages. There are also hundreds of community-built AppImages for other popular applications like Atom, Arduino, Blender, Chromium, GIMP and many more available from [AppImageHub](https://appimage.github.io).

After downloading an AppImage file, all you have to do is make it executable, and then run it. To make an AppImage executable, simply right click the file, go to "Permissions", and check "Allow this file to run as a program".

![](screenshot-appimage-properties.png)

MassOS includes **FUSE 2** out of the box, which is required by AppImages, and unlike many other modern distros, the MassOS developers have no plans to remove or deprecate FUSE 2 support. This will ensure, even on the newest versions of MassOS, older AppImages will continue to run successfully.

## Homebrew
[Homebrew](https://brew.sh) is a ports-like package manager which supports macOS as well as almost any GNU/Linux distribution. It supports installing precompiled binary packages ("bottles"), precompiled graphical apps ("casks"), as well as automatically compiling from source any programs which do not have a binary package available.

### Installing Homebrew
**NOTE**: Installing Homebrew requires around 700MB of disk space, not including any packages you might later install with it.

Homebrew can be installed on MassOS by running the following command in a terminal:
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

When prompted, type your user password and press enter. This will install Homebrew to the directory `/home/linuxbrew`. If you are not an administrator on the system, the script can instead install Homebrew under your home directory, but this is **NOT** recommended, as precompiled binary packages ("bottles") expect the standard `/home/linuxbrew` location, and installations outside of this prefix will require most packages to be compiled from source.

![](screenshot-brew-01.png)

Press enter at the next confirmation prompt, and be patient. The installation may take some time.

![](screenshot-brew-02.png)

Once the installation is finished, you'll need to set up the environment to be able to use Homebrew. Run the following commands (you may optionally omit the commands for shells you do not use, but we recommend at least running the command for Bash, which is the default shell on MassOS):
```sh
# For Bash:
/home/linuxbrew/.linuxbrew/bin/brew shellenv bash >> ~/.bashrc
# For ZSH:
/home/linuxbrew/.linuxbrew/bin/brew shellenv zsh >> ~/.zshrc
# For fish:
mkdir -p ~/.config/fish/conf.d && /home/linuxbrew/.linuxbrew/bin/brew shellenv fish > ~/.config/fish/conf.d/linuxbrew.conf
```

Alternatively, if your installation is **local** (unprivileged), run the following commands _instead of the ones above_:
```sh
# For Bash:
~/.linuxbrew/bin/brew shellenv bash >> ~/.bashrc
# For ZSH:
~/.linuxbrew/bin/brew shellenv zsh >> ~/.zshrc
# For fish:
mkdir -p ~/.config/fish/conf.d && ~/.linuxbrew/bin/brew shellenv fish > ~/.config/fish/conf.d/linuxbrew.conf
```

Now Homebrew has been successfully installed, **you must restart your terminal session**, i.e. closing and restarting your terminal application, or logging out and logging back in if you are using a tty or are connected remotely via SSH.

### Using Homebrew
**NOTE:** Do **NOT** run `brew` commands with `sudo`. They should be run as your unprivileged user. If there are multiple users on your system, only the user who originally installed Homebrew can install/manage Homebrew packages. Other users should instead install their own local copy of Homebrew (described above as an "unprivileged" installation).

**NOTE:** If a program is installed with `brew`, it will take priority in your PATH over any existing system-installed copy (i.e. if the program is built in to MassOS). As such, we recommend checking if the program you want to install is already included on MassOS, and if so, seeing if the system-installed copy suits your needs without needing to also install it from Homebrew. Furthermore, the MassOS developers **strongly discourage** installing **GCC** from Homebrew (even if the official Homebrew documentation recommends it), because overriding MassOS's compiler with Homebrew's compiler can cause unexpected runtime issues.

To install a package, run:
```sh
brew install <package-name>
```

For example:
```
brew install docker
```

To update packages, run:
```
brew update
```

To search for a package, run:
```
brew search <search-query>
```

For example:
```
brew search docker
```

To list all installed packages, run:
```
brew list
```

To uninstall a package:
```
brew uninstall <package-name>
```

For example:
```
brew uninstall docker
```

For full/complete usage details, see the following commands:
```
brew help
man brew
```

## Snapd
Canonical's distribution-independent package manager, **snapd**, is supported on MassOS, however it is not installed by default, due to its controversy within the GNU/Linux community. Nonetheless, it can provide easy access to some software packages unavailable through Flatpak. Furthermore, unlike Flatpak, snapd is not limited only to GUI applications - many command-line programs are distributed through snapd too.

To install snapd, run the following command, and answer `y` when prompted:
```
sudo massos-snapd install
```
You will need to restart your computer before you can use snapd. The `massos-snapd` program will prompt to restart automatically; it is strongly recommended to answer `y` again to proceed.

The default graphical software application on MassOS, **GNOME Software**, does NOT support finding, installing or managing snap packages. However, you can instead install **App Center** (also known as **Snap Store**). If you wish to so, run the following command:
```
snap install snap-store
```

snapd may not automatically be upgraded after you install a MassOS system upgrade. To upgrade snapd _after_ upgrading MassOS, run the install command again:
```
sudo massos-snapd install
```

You can check the install status of snapd by running the following command:
```
sudo massos-snapd status
```

You can update all your installed snaps by running the following command:
```
sudo snap refresh
```

## MassOS Software Index
The MassOS Software Index (currently work-in-progress) is an attempt to provide detailed information on how to install a wide range of software on MassOS, primarily software that is not available through conventional means (e.g., Flatpak). Although it is under development, it may contain the program(s) you're looking for - feel free to check it out at [MassOS Software Index](https://github.com/MassOS-Linux/MassOS/wiki/MassOS-Software-Index).
