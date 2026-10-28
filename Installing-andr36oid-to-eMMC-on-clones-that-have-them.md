### How to install
The console has a guided installer that will guide you through the process. However, for safety reasons, the Android kernel normally does not power the eMMC. You first need to enable it.

* Open Settings > System > Advanced > Kernel Tweaks
* Scroll until you find the eMMC settings.
* Set the eMMC discovery option to Enabled. Set the eMMC speed below to HS200 (try the lower speeds if that speed fails).
* Reboot the console when it asks you to when exiting Kernel Tweaks.
* After reboot, go back into Settings > System > Advanced. Here, you will now find two new options; one to see your eMMC, and one to install Android to it.
* The installation process has four steps, and three of them will need to reboot your console to verify it is capable of running a different part of the installation. This is for your console's safety, and expected.

The install wizard will backup your existing eMMC data. It is highly recommended to copy that backup off the SD card to a secure location should you ever want to return to the manufacturer OS install, or need the boot files contained within.

### The "Royal Setup"
I call this the royal setup, because it literally doubles your data rates in some scenarios.
The principle is simple: You install andr36oid to your eMMC, but leave user data on your SD card (which you keep in the console). This accomplishes one thing: System reads go to the eMMC, and only game and app activity ever touch your SD card. This way, the eMMC does all the system-loading stuff, and the SD card can focus solely on loading game data.

If you can set it up like this, you will gain faster app and game launches and your eMMC no longer goes to waste, if you would use an SD card anyway.

There is no tutorial here; the guided installer offers this as an option during the installation. This is just to make you aware of its benefits.
You also gain an additional tile in your power menu (one for SD, one for eMMC activity).

### Warning
I have tested eMMC install on three clones, and all of them have succeeded.

**That being said, this messes with the deepest level of storage media your console has.**
**A full brick would be unexpected, but it is not entirely impossible.**