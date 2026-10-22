**Please note that releases in October 2026 and forward are fundamentally different from earlier builds.**
We still built an experimental upgrade path in our [SD flasher](https://github.com/andr36oid/andr36oid_sdflasher), however we do not guarantee that the upgrade will go flawlessly. In our testing, it did, but your mileage may vary.

Future upgrades will work as usual again (via the flasher - possibly OTA in future updates), but for the jump since our Spring release and our October release, we HIGHLY recommend reinstalling to get the full experience. Upgrading will cause the system to start in already-installed mode, preventing some of the system optimizing first-setup steps from running.

# How to upgrade
**If the data on the console is valuable, please make an image of the SD card first.**
We cannot 100% guarantee that the upgrade will leave the SD card in a bootable state

Insert your andr36oid SD card into your computer. Use the SD Flasher to select the SD card reader, and choose whether to upgrade or reinstall the card. Reinstalling the card will completely wipe it, including EASYROMS. Upgrading will leave the Android data partition and EASYROMS in place and only upgrade the partition table, bootloader, system boot partition and creates the new cache, vendor and metadata partitions.

The flasher will guide you through the process. Good luck.