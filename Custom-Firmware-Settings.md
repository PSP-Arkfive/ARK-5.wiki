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
Change the CPU clock speed (in MHz) when in-game. Any value above 333MHz is overclocking and can have varying effects on stability.


# CPU Clock in XMB
Change the CPU clock speed (in MHz) when in the XMB. Any value above 333MHz is overclocking and can have varying effects on stability.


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
Enables a cache for the Inferno ISO driver, helps reduce I/O access.

