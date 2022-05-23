![Crystal Dock](https://github.com/dangvd/crystal-dock/raw/main/images/crystal-dock.jpg)

# What is Crystal Dock

Crystal Dock is a cool dock (desktop panel) for Linux desktop, with the focus on attractive user interface, being simple and easy to use, and cross-desktop support.

## Main features

- Smooth parabolic zooming and translucent effect
- Supported components: Application Menu, Pager, Programs/Task Manager, Clock
- Multiple docks support
- Integration with various desktop environments (KDE Plasma, GNOME, XFCE, MATE, Cinnamon, LXQt): special menu entries (e.g. Log Out), specific default launchers, setting wallpapers
- Support for setting different wallpapers for different virtual desktops
- Separate configs for separate desktop environments

## Recommended icon theme

A good icon theme to use with Crystal Dock is the Crystal Remix icon theme: https://github.com/dangvd/crystal-remix-icon-theme

## License

Crystal Dock is licensed under the GNU General Public License v3.0

## Dependencies

Crystal Dock is written in C++ and depends on:
- Qt5 as the GUI framework
- KWindowSystem as a high-level API to access the window system

# How to install

## Download and install from a binary package

Currently there is a DEB package for the Debian distribution and its derivatives (Ubuntu, Mint etc) and a RPM package for Fedora/OpenSuSE distributions.

To install the binary package, simply click on the package from the file manager to launch the default package installer. Or you can also use the command line (e.g. apt or dnf) to install it.

After the installation, Crystal Dock can be launched from the Application Menu (Utilities category), or from the command line by running:
```
$ crystal-dock
```

## Build from the source code

Dependencies development packages: to build from the source code, Qt5 and KWindowSystem development packages are required.
- On Debian-based distributions, they can be installed by running:
```
$ sudo apt install extra-cmake-modules qtbase5-dev libkf5windowsystem-dev
```
- For Fedora, install the following packages: extra-cmake-modules qt5-devel kf5-kwindowsystem-devel

To build, run:
```
$ mkdir -p build && cd build && cmake ../src
$ make
```

To launch the program:
```
$ ./crystal-dock
```

To install, run:
```
$ sudo make install
```

After the installation, Crystal Dock can be launched from the Application Menu (Utilities category), or from the command line:
```
$ crystal-dock
```

To uninstall, run:
```
$ sudo make uninstall
```

To execute the automated tests, run:
```
$ make test
```

# Initial set-up

![Welcome Dialog](https://github.com/dangvd/crystal-dock/raw/main/images/welcome.jpg)

When Crystal Dock runs for the first time, a welcome dialog will be displayed. Select the features and the initial position of your first panel to start.

# Components

Crystal Dock supports the following components:
* Application Menu
* Pager
* Programs/Task Manager
* Clock

## Application Menu

![Application Menu](https://github.com/dangvd/crystal-dock/raw/main/images/application-menu.jpg)

### Application Menu features

* Traditional cascading application menu, organized by categories
* Search-as-you-type search box
* Special menu entries such as Session - Log Out

### Application Menu settings

![Application Menu Settings](https://github.com/dangvd/crystal-dock/raw/main/images/application-menu-settings.jpg)

Right-click on the Application Menu to bring up its context menu, from there you can access the Application Menu Settings dialog. You can then set the name, icon size, font size and background transparency.

## Pager

![Pager](https://github.com/dangvd/crystal-dock/raw/main/images/pager.jpg)

### Pager features

* Clicking on a virtual desktop icon switches to that virtual desktop, or, if it's already the current desktop, shows/hides the desktop
* Can set different wallpapers for different virtual desktops
* If individual wallpapers are set, the icons will be the mini version of the wallpapers

### Set different wallpapers for different virtual desktops

![Pager Wallpaper Settings](https://github.com/dangvd/crystal-dock/raw/main/images/pager-wallpaper-settings.jpg)

Right click on a desktop icon on the pager, and select "Set Wallpaper for Desktop X" and choose the image for the wallpaper.

This will work even if the Desktop Environment does not support different wallpapers for different virtual desktops. Crystal Dock gets around it by updating the wallpaper whenever the user changes the virtual desktop.

## Programs/Task Manager

![Programs/Task Manager](https://github.com/dangvd/crystal-dock/raw/main/images/programs-task-manager.jpg)

### Programs/Task Manager features

Each program is represented by an icon on the Programs/Task Manager section of the dock panel. You can use it to launch the program as well as manage its tasks (instances):
* If there's no rounded square background around the icon, no current task (instance) of the program is running. You can left click on the icon to launch a new instance.
* If there's a rounded square background around the icon, some instances of the program are running. You can shift left click on the icon to launch a new instance. Left clicking will active the instances, and cycle through them in case of multiple instances.
* The current active program has a brighter rounded square background.
* You can pin a running task to make it always appear on the dock.
* You can unpin a program to make it disappear if it has no instance running.

### Program context menu

![Programs Context Menu](https://github.com/dangvd/crystal-dock/raw/main/images/program-context-menu.jpg)

Right-click on a program icon to bring up its context menu to:
* Pin/unpin a program: as described above
* Launch a new instance: you can also simply click on the program icon (if no instance is running) or shift-click on the program icon (if it has some instance running) to launch a new instance
* Edit the program launchers: from here you can re-order the launchers, or add a special launcher (e.g. Lock the screen), or delete the launchers.
* Access the task manager settings dialog: from here you can set, for example, whether you only want to show the tasks from the current virtual desktop.

## Clock