**Short answer:** Please use the official flasher!

**Long answer:**

You can manually do what the flasher does.

* After writing the image with the tool of your choosing, open the BOOT partition on the card.
* Create ONE of these two files:
   - `.noroms` - don't create "EASYROMS"
   - `userdata-size.txt` - put in here the amount of storage to allocate to Android's data partition in GiB (e.g. "32"). The rest goes to EASYROMS.
* Copy over the correct DTB files for your console into the root of the boot partition, including a splash screen image matching your screen resolution.
* Eject and boot the andr36oid card.