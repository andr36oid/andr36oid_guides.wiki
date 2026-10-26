The console has a guided installer that will guide you through the process. However, for safety reasons, the Android kernel normally does not power the eMMC. You first need to enable it.

* Open Settings > System > Advanced > Kernel Tweaks
* Scroll until you find the eMMC settings.
* Set the eMMC discovery option to Enabled. Set the eMMC speed below to HS200 (try the lower speeds if that speed fails).
* Reboot the console when it asks you to when exiting Kernel Tweaks.
* After reboot, go back into Settings > System > Advanced. Here, you will now find two new options; one to see your eMMC, and one to install Android to it.

The install wizard will backup your existing eMMC data. It is highly recommended to copy that backup off the SD card to a secure location should you ever want to return to the manufacturer OS install, or need the boot files contained within.