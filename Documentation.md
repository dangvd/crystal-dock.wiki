![Crystal Dock](https://github.com/dangvd/crystal-dock/raw/main/images/crystal-dock.jpg)

# What is Crystal Dock

Crystal Dock is a cool dock (desktop panel) for Linux desktop, with the focus on attractive user interface, simplicity and cross-desktop support.

The current version (version 2) supports Budgie, Hyprland, KDE Plasma 6, Labwc, LXQt, Niri, Sway and Wayfire on Wayland. Other desktop environments and compositors will be considered when they run on Wayland and provide sufficient APIs. The previous version (version 1) supports KDE Plasma 5, GNOME, LXQt, Cinnamon and MATE on X11.

## Main features

* Smooth parabolic zooming and translucent effect
* Four visual styles: Glass 3D, Glass 2D, Flat 2D and Metal 2D with various appearance settings
* Supported components: Application Menu (Application Launcher), Launcher/Task Manager, Trash, Wi-Fi Manager, Volume Control, Battery Indicator, Keyboard Layout, Version Checker, Clock and (on some environments) Pager
* Multiple docks support
* Integration with various desktop environments / compositors: specific default launchers, special menu entries (e.g. Log Out)
* Separate configs for separate desktop environments / compositors

## Icon theme

Crystal Dock simply uses the system icon theme. The one shown in the screenshots is Crystal Remix icon theme: https://github.com/dangvd/crystal-remix-icon-theme

## License

Crystal Dock is licensed under the GNU General Public License v3.0

# How to install

## Download and install from a binary package

If there's a binary package (DEB/RPM), it's preferable to use it to install: see the [Releases](https://github.com/dangvd/crystal-dock/releases) page.

To install the binary package, simply click on the package from the file manager to launch the default package installer. Or you can also use the command line (e.g. zypper, apt or dnf) to install it.

After the installation, Crystal Dock can be launched from the Application Menu (Utilities/Accessories category), or from the command line by running:
```
$ crystal-dock
```

## Build from the source code

See [Build from the source code](https://github.com/dangvd/crystal-dock#build-from-the-source-code)

# Initial set-up

When Crystal Dock runs for the first time, a welcome dialog will be displayed. Select the initial features, style, and position of your first panel to start.

# Components

Crystal Dock supports the following components:
* Application Menu
* Launcher/Task Manager
* Trash
* Wi-Fi Manager
* Volume Control
* Battery Indicator
* Keyboard Layout
* Version Checker
* Clock
* Pager: only on KDE Plasma 6 and LXQt (KWin)

## Application Menu

![Application Menu](https://github.com/dangvd/crystal-dock/raw/main/images/application-menu.jpg)

### Application Menu features

* Traditional cascading application menu, organized by categories
* Search-as-you-type search box
* Special menu entries such as Session - Log Out

### Application Menu settings

Right-click on the Application Menu to bring up its context menu, from there you can access the Application Menu Settings dialog. You can then set the name, icon size, font size and background transparency.

## Launcher/Task Manager

### Launcher/Task Manager features

Each program is represented by an icon on the Launcher/Task Manager section of the dock panel. You can use it to launch the program as well as manage its tasks (instances):
* If there's no visual indicator next to the icon, no current task (instance) of the program is running. You can left click on the icon to launch a new instance.
* If there's a visual indicator, some instances of the program are running. The dock indicates the number of running tasks as 1, 2, 3 or 4+. You can shift left click on the icon to launch a new instance. Left clicking will active the instances, and cycle through them in case of multiple instances.
* The dock also indicates the current active task.
* There's an option in Task Manager Settings to set "group tasks by application" On/Off. The default is On. If it's set to Off and if an application has more than one task, each task will have its own icon on the dock and each icon will have the first letter of the window title drawing on it to help distinguish them.
* You can pin a running task to make it always appear on the dock.
* You can unpin a program to make it disappear if it has no instance running.

### Program context menu

Right-click on a program icon to bring up its context menu to:
* Pin/unpin a program: as described above
* Launch a new instance: you can also simply click on the program icon (if no instance is running) or shift-click on the program icon (if it has some instance running) to launch a new instance
* Edit the program launchers: from here you can re-order the launchers, add a special launcher (e.g. Lock the screen), or delete the launchers. You can also drag-and-drop from Crystal Dock / Plasma / LXQt application list to Edit Launchers dialog to add new launchers
![Edit Launchers](https://github.com/dangvd/crystal-dock/raw/main/images/edit-launchers.jpg)
* Access the task manager settings dialog: from here you can set, for example, whether you only want to show the tasks from the current virtual desktop.

## Trash

This allows the user to quickly access the Trash (Bin) as well as empty it.

## Wi-Fi Manager

This allows the user to scan for Wi-Fi networks and connect/disconnect them.

## Volume Control

This allows the user to set the volume level or mute/unmute it.

## Battery Indicator

This shows the battery level if the device has a battery.

## Keyboard Layout

This allows the user to select the keyboard layout to type in different languages. Requires IBus as the backend.

## Version Checker

This periodically (hourly or daily) checks if a new version has been released and notifies the user. It also warns the user if they are using an Alpha/Beta version.

## Clock

Features:
* Left click on the clock shows the calendar
* Right click on the clock shows the clock's context menu with settings for 24/12 clock format, font size and font family.

## Pager

On KDE Plasma 6 and LXQt (KWin), the Pager component is also supported.

### Pager features

* Clicking on a virtual desktop icon switches to that virtual desktop, or, if it's already the current desktop, shows/hides the desktop
* Can set different wallpapers for different virtual desktops
* If individual wallpapers are set, the icons will be the mini version of the wallpapers

### Set different wallpapers for different virtual desktops

Right click on a desktop icon on the pager, and select "Set Wallpaper for Desktop X" and choose the image for the wallpaper.

This will work even if the Desktop Environment does not support different wallpapers for different virtual desktops. Crystal Dock gets around it by updating the wallpaper whenever the user changes the virtual desktop.

# Panel settings

![Panel Settings](https://github.com/dangvd/crystal-dock/raw/main/images/panel-settings.jpg)

The panel settings menu can be accessed from the (right-click) context menu of any component. From here you can access various actions. For details see the sub-sections below.

## Panel actions

![Multiple Docks](https://github.com/dangvd/crystal-dock/raw/main/images/multiple-docks.jpg)

There are 3 panel actions in the panel settings that allows the user to manage multiple docks:
* Add Panel: adds a new dock panel. On the screenshot above, you can see 2 dock panels: the bottom one has all the components while the right one only has the launchers for some system commands (e.g. Log Out and Reboot).
* Clone Panel: clones the current dock panel, i.e., adds a new one that is exactly like the current one. This is useful, for example, when you have multiple screens and want to duplicate the current dock on all of them.
* Remove Panel: removes the current panel. You can only remove a panel if it's not the last one.

## Visual styles

The user can switch between Glass 3D, Glass 3D, Flat 2D and Metal 2D style. Also they can turn floating panel on/off.

For aesthetic reasons, in Glass 3D style, the dock only appears 3D in Bottom position.

## Appearance settings

![Appearance Settings](https://github.com/dangvd/crystal-dock/raw/main/images/appearance-settings.jpg)

This dialog allows the user to change various settings such as minimum/maximum icon size, background color, background transparency level, etc. The appearance settings will apply to all the dock panels.

## Position

This action sets the position of the dock panel to either Top, Bottom, Left, Right of the screen.

## Visibility

This action sets the visibility of the dock panel. The visibility options are: Always Visible, Auto Hide, Always On Top and (on KDE Plasma 6 and LXQt-KWin) Intelligent Auto Hide:
* Always Visible: the dock is always visible and reserves part of the screen for itself.
* Auto Hide: the dock hides itself when the user leaves it and shows itself when the user moves the mouse on the edge of the screen that the dock resides.
* Always On Top: the dock is always visible but does not reserve any part of the screen for itself.
* Intelligent Auto Hide: the dock hides itself when there's a window covering it or there's a maximized window.

## Optional features

This allows the user to turn on/off optional components of the dock panel: Application Menu, Task Manager, Clock and (if supported) Pager.

## Online documentation

This action opens this documentation page in the web browser.

## About Crystal Dock

This action shows a simple About dialog with information on the version of the dock that the user is using, as well as the author and license.

## Exit

This will exit the dock program.

## Screen

If there are multiple screens, this action will be displayed to allow the user to select the screen the dock panel resides on.

# Config location

If you want to examine Crystal Dock's configs in the file manager, the location of the config directory is $XDG_CONFIG_HOME/crystal-dock (since v2.16) or $HOME/.crystal-dock-2 (until v2.15) or $HOME/.crystal-dock (for v1).
