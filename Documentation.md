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

# How to install

## Download and install from a binary package

If there's a binary package (DEB/RPM), it's preferable to use it to install: see the [Releases](https://github.com/dangvd/crystal-dock/releases) page.

To install the binary package, simply click on the package from the file manager to launch the default package installer. Or you can also use the command line (e.g. apt or dnf) to install it.

After the installation, Crystal Dock can be launched from the Application Menu (Utilities/Accessories category), or from the command line by running:
```
$ crystal-dock
```

## Build from the source code

See [Build from the source code](https://github.com/dangvd/crystal-dock#build-from-the-source-code)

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

![Clock](https://github.com/dangvd/crystal-dock/raw/main/images/clock.jpg)

Features:
* Left click on the clock shows the calendar
* Right click on the clock shows the clock's context menu with settings for 24/12 clock format, font size and font family.

# Panel settings

![Panel Settings](https://github.com/dangvd/crystal-dock/raw/main/images/panel-settings.jpg)

The panel settings menu can be accessed from the (right-click) context menu of any component. From here you can access various actions. For details see the sub-sections below.

## Panel actions

![Multiple Docks](https://github.com/dangvd/crystal-dock/raw/main/images/multiple-docks.jpg)

There are 3 panel actions in the panel settings that allows the user to manage multiple docks:
* Add Panel: adds a new dock panel. On the screenshot above, you can see 2 dock panels: the bottom one has all the components while the right one only has the launchers for some system commands (e.g. Log Out and Reboot).
* Clone Panel: clones the current dock panel, i.e., adds a new one that is exactly like the current one. This is useful, for example, when you have multiple screens and want to duplicate the current dock on all of them.
* Remove Panel: removes the current panel. You can only remove a panel if it's not the last one.

## Appearance settings

![Appearance Settings](https://github.com/dangvd/crystal-dock/raw/main/images/appearance-settings.jpg)

This dialog allows the user to change various settings such as minimum/maximum icon size, background color, background transparency level, etc. The appearance settings will apply to all the dock panels.

## Position

This action sets the position of the dock panel to either Top, Bottom, Left, Right of the screen.

## Visibility

This action sets the visibility of the dock panel. There are 5 visibility options: Always Visible, Auto Hide, Windows Can Cover, Windows Can Cover (Quiet) and Windows Go Below:
* Always Visible: the dock is always visible and reserves part of the screen for itself.
* Auto Hide: the dock hides itself when the user leaves it and shows itself when the user moves the mouse on the edge of the screen that the dock resides.
* Windows Can Cover (i.e. Intellihide): allows maximized windows to cover a dock panel. If covered, the dock panel will show itself when the user moves the mouse to the edge of the screen that the dock resides.
* Windows Can Cover (Quiet): the windows will completely cover the dock and the dock will not be activated if the user moves the mouse to that edge of the screen. The only way to see it is to resize/minimize the covering windows to uncover the dock. The benefit of this mode over the previous mode is to prevent activating the dock accidentally, thus having complete control of when to activate it.
* Windows Go Below: doesn't reserve screen space but maximized windows will go below a dock, unless the window is set to "Keep Above Others".

## Optional features

This allows the user to turn on/off optional components of the dock panel: Application Menu, Pager, Task Manager, Clock.

## Online documentation

This action opens this documentation page in the web browser.

## About Crystal Dock

This action shows a simple About dialog with information on the version of the dock that the user is using, as well as the author and license.

## Exit

This will exit the dock program.

## Screen

If there are multiple screens, this action will be displayed to allow the user to select the screen the dock panel resides on.

# Config location

If you want to examine Crystal Dock's configs in the file manager, the location of the config directory is $HOME/.crystal-dock

# Troubleshooting

**Graphical issue:** There is a black border around the dock whenever the mouse moves on it.

This is due to lack of a compositor in the window manager. For example, if you use Openbox as your window manager in LXQt, you need a compositor such as Xcompmgr.
