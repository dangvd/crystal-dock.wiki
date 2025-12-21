**1. How to make sure the icons on the dock are displayed properly ?**

Crystal Dock is a Qt app and it simply uses Qt's system icon theme. To set it:
- On KDE Plasma and LXQt: you can simply set it in the System Settings
- On other compositors (Budgie, Hyprland, Labwc, Niri, Sway and Wayfire): you can use a tool such as qt6ct. If you use qt6ct, remember to add this line to /etc/environment file (or your compositor's environment file): 

```
QT_QPA_PLATFORMTHEME=qt6ct
```

**2. How to distribute Crystal Dock with a pre-set configuration ?**

During the first run, if one of the directory in $XDG_CONFIG_DIRS contains a crystal-dock directory, that will be copied over to $XDG_CONFIG_HOME/crystal-dock before the dock starts.

**3. How to fix: When using a Kvantum theme, there is a big blur rectangular area around the dock ?**

Disabling this option in Kvantum settings should fix the problem: Blur explicitly translucent windows

You need to restart the dock for the change to take effect.

**4. How to fix: When using a Kvantum theme, Crystal Dock's dialogs have transparent background ?**

Adding crystal-dock to the list of Opaque Apps in Kvantum settings should fix it.

You need to restart the dock for the change to take effect.

**5. Something is not working ?**

The first step is to run crystal-dock from a terminal and see what error it outputs. Then create a bug on https://github.com/dangvd/crystal-dock/issues with the details.

