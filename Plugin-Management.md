# Installing Plugins
Plugins for PSP Custom Firmware are distributed in the PSP executable format PRX.
<p>Copy the PRX file and any other file it needs to the /SEPLUGINS/ folder.
<p>Some plugins will require a whole folder to be copied into /SEPLUGINS/, such is the case for CXMB.
<p>Installing the files is not enough though, you need to tell ARK when the plugin actually loads.
<p>Plugins might only work in some places, so it is important that they are well configured.

- `Always` or `All`: the plugin should load everywhere.
- `Game`: the plugin will load on PSP Games and Homebrew.
- `VSH` or `XMB`: the plugin will load only in VSH (the XMB).
- `POPS` or `PS1`: the plugin will load only in PS1 Games.
- `UMD` or `ISO`: the plugin will load only in PSP Games (either physical or digital).
- `Homebrew`: the plugin will load only on PSP Homebrew.
- `Game ID`: the plugin will only load in the Game ID specified.

Most plugins will let you know how to properly configure them.
<p>You can either use the XMB or the Custom Launcher to configure and manage plugins, we will cover both.


# Configuring Plugins (XMB)
In the Extras section (or Games section if there is no Extras section) you will find the Plugins Manager.

![pic_0011.bmp](https://github.com/user-attachments/files/34450418/pic_0011.bmp)

The manager will display a list of plugins that are either currently configured or installed but not configured.
<p>Selecting a configured plugin will allow you to change its current status, or remove it.

![pic_0015.bmp](https://github.com/user-attachments/files/34450568/pic_0015.bmp)
- Note: removing the plugin will de-configure it but will not delete its file or files.

An installed but not yet configured plugin, or a plugin configured per-game, will show an entry displaying "None" as the status.
<p>Selecting the plugin will allow you to configure it.

![pic_0002.bmp](https://github.com/user-attachments/files/34450642/pic_0002.bmp)

If you wish to configure a plugin for a specific game, first you need to boot into the game and then exit back to the XMB.

![pic_0003.bmp](https://github.com/user-attachments/files/34450686/pic_0003.bmp)

When selecting the plugin to configure, the game ID of the last played game will become an option at the end of the list.

![pic_0005.bmp](https://github.com/user-attachments/files/34450694/pic_0005.bmp)


# Configuring Plugins (Custom Launcher)
