# Activate Flash and WMA Codecs
For WMA and Flash playback the PSP console requires activating the codecs via conecting online to a server that no longer exists.
<p>This custom firmware setting allows to bypass the online connection and activate the codecs directly, no internet connection required.


# USB Device
Change which device gets mounted when the console is connected to a computer via USB.

- Memory Stick (or Internal Memory).
- Flash partitions.
- UMD drive (helpul for creating backups of your UMDs).


# USB Read-Only
Prevents writing to the device mounted via USB connection. Specially useful to protect flash0 filesystem.

- Auto: the default behavior, read-only is applied to flash0.
- Off: disable read-only.
- On: enable read-only.


# USB Charge
The regular USB charge setting only works when the console is in USB mode in the XMB, this setting enables it everywhere.


# CPU Clock in Game
Change the CPU clock speed (in MHz) when in-game.
<p>The higher the clock speed the better performance at the expense of more battery consumed.
<p>Warning: Any value above 333MHz is overclocking and can have varying effects on stability, including glitches and crashes.


# CPU Clock in XMB
Change the CPU clock speed (in MHz) when in the XMB.
<p>The higher the clock speed the better performance at the expense of more battery consumed.
<p>Warning: Any value above 333MHz is overclocking and can have varying effects on stability, including glitches and crashes.


# Overclock Values
Select the table of values used for overclocking.

- Auto: choose a table of values based on console model.
- Table 1: set of values best suited for earlier models.
- Table 2: set of values best suited for later models.


# WPA2 Support
Patch to replace WPA1 with support for WPA2. Compatibility with routers may vary as the PSP wifi chip is considered obsolete by today's standards.


# Autoboot Launcher
Automatically boot into the custom launcher instead of the XMB.


# Use Extra Memory
Defines the behavior of extra RAM usage on supported models.

- Off: completely disables use of extra ram, this is the same as stock behavior. Please note that this could cause compatibility issues with homebrew that requires extra ram to function properly.
- Default: extra ram is given to user partition on homebrew that require it.
- Auto: same as default but when extra ram is unused then certain plugins are loaded into it to avoid consuming user memory.
- Force +16MiB: forces 16MiB of extra ram into user partition, for a total of 40MiB.
- Force MAX: forces the maximum amount of ram possible onto user partition. This gives 55MiB on PSP and 52MiB on PS Vita.


# Memory Stick Speedup
Enables a cache that helps speed up memory stick access by reducing amount of I/O reads issued.
<p>Can greatly help in scenarios where there are many I/O reads of consecutive data.
<p>You can choose the size of the cache between 4KiB, 8KiB and 16KiB.


# Inferno Cache
Enables a cache for the Inferno ISO driver, helps reduce I/O access. The configuration allows changing the replacement policy (or disable the cache entirely).
<p>Size of the cache is determined by the CFW and cannot be changed by the user, this is for stability purposes.

- Off: disable the cache.
- LRU: Least Recently Used policy.
- RR: Random Replacement policy.


# Disable PSP Go Pause
Prevents using the PSP Go pause feature. This is automatically turned on by the CFW when extra ram is being given to the user partition.


# Old Plugins on ef0
Patches plugins to access internal memory on PSP Go instead of memory stick. Makes old plugins compatible with PSP Go.


# Prevent hibernation deletion on PSP Go
Prevents hibernation (paused game) from being deleted.


# Skip Sony logos
Skips Sony logos and animations when booting the console and/or a game.

- Disabled: stock behavior (both coldboot and gameboot are displayed).
- Enabled: both coldboot and gameboot are skipped.
- GameBoot: only skip gameboot animation.
- ColdBoot: only skip coldboot animation.


# Hide PIC0 and PIC1"
Hides background images that games have when hovering over them in the XMB. This reduces I/O and thus speeds up the UI.

- Disabled: do not hide any of them, stock behavior.
- Enabled: hide both.
- PIC0: hide PIC0.PNG only.
- PIC1: hide PIC1.PNG only.


# Hide MAC Address
Hide the console's MAC address in the system information section.


# Hide DLC
Hide DLC entries in the XMB's game section. DLC entries are not bootable and the XMB wastes time displaying them.


# Turn off LEDs
Completely turn off all of the console's LEDs, can help reduce battery consumption and help playing in the dark.


# Disable UMD Drive
Completely disables the UMD drive, prevents it from being used and accessed by the system.
<p>Can help with consoles that have a broken UMD drive.


# Disable Internal Storage
Completely disables the PSP Go's Internal Memory, prevents it from being used and accessed by the system.
<p>Can help with consoles that have a broken Internal Memory.


# Disable Analog Stick
Completely disable any analog stick input, helpful for consoles with very bad stick drift.


# Vita-style mute
Allows muting the console by holding both Volume Up and Volume Down keys like on PS Vita.
<p>Useful for PSP Street that has no Note button.


# UMD Region
Temporarily changes the UMD drive region to allow playback of region locked UMDs (very common in the UMD Video format).


# VSH Region
Temporarily changes the console's region, which can unlock certain apps only available to some regions.


# Confirm Button
Changes the button used for confirmation (X or Circle). This setting is applied system-wide.


# Battery Convert
Converts the console's battery to and from a Pandora Battery.
<p>Only doable on consoles that are capable of writing to the battery's EEPROM (1K and very early 2K models).


# QA Flags
Enables the QA flags like testkits and devkits have.
<p>This makes the Debug menu appear in the XMB, though it is largely useless on retail models.


# Delete PSP Go Pause
Forces the deletion of PSP Go's hibernation (paused game), bypassing the setting that prevents its deletion.


# Reset Settings
Resets ARK and the launcher's settings to default values.