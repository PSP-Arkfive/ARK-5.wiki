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
In the Custom Launcher you will also find a Plugin Manager. In this case, it will only display configured plugins.

![pic_0016.bmp](https://github.com/user-attachments/files/34450900/pic_0016.bmp)
- You can use this submenu to enable, disable and remove (de-configure) plugins.

To actually configure a plugin you need to use the File Browser and navigate to the /SEPLUGINS/ folder.

![pic_0017.bmp](https://github.com/user-attachments/files/34450938/pic_0017.bmp)

Locate your plugin file (the PRX) and open it, a pop-up will appear asking you to choose how to configure the plugin.

![pic_0018.bmp](https://github.com/user-attachments/files/34451061/pic_0018.bmp)

To install per-game plugins you have to go to the Game Manager, locate the game you want to configure the plugin for and open the information window.

![pic_0019.bmp](https://github.com/user-attachments/files/34451129/pic_0019.bmp)

Pressing the accept button when hovering on the Game ID will copy it to the clipboard.
<p>You can also you the File Path, but for retail games it's recommended to use the Game ID.


# Configuring Plugins (Manually)
A third option for managing plugins is to do it manually.
<p>You can do this by editing (or creating if it doesn't exist) the PLUGINS.TXT file inside the /SEPLUGINS/ folder.
<p>Each line configures one plugin.
<p>Use the keywords explained above (`always`, `game`, `vsh`, `pops`, etc).
<p>Followed by, and separated by a commas, the path of the PRX file.
<p>and the state of the plugin (on, off, enable, disable, 1, 0).
<p>
<p>

`xmb, ms0:/SEPLUGINS/cxmb.prx, on`

`game, ms0:/seplugings/cwcheat/cwcheat.prx, on`

`ps1, ms0:/seplugins/popsloader/popsloader.prx, on`

`ULUS10041, ms0:/seplugins/cheatdevice_remastered.prx, on`

<p>
<p>You can enable a plugin and disable it for specific runtimes.
<p>

- Enable psplink everywhere but the XMB.

`always, ms0:/psplink/psplink.prx, on`

`vsh, ms0:/psplink/psplink.prx, off`

- Enable cwcheat in all games but GTA LCS. The `psp` keyword is used for all retail PSP games, no homebrew.

`psp, ms0:/seplugings/cwcheat/cwcheat.prx, on`

`ULUS10041, ms0:/seplugins/cwcheat/cwcheat.prx, off`

