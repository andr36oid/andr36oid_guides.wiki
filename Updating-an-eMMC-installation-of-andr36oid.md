### If you chose to save the data partition to eMMC:
Flash a regular andr36oid SD card. Insert it into the OS slot. Go through the initial setup process if you need to, then enable eMMC in Kernel Tweaks. 

Open the eMMC Installer. It will detect the eMMC already contains Android, and offer you to update it with the build that is on the SD card.

It might detect that you have no backup of the eMMC on the card you flashed. In this case, you can adopt the eMMC install to the andr36oid install you are updating with. This poses no danger and is reversible.

### If you chose to keep system on eMMC and Android userdata on SD card:
Simply update the andr36oid datacard as if it were a normal install of andr36oid. The flasher will make the SD card bootable again, and on the next start, andr36oid boots from the SD card again. Then, head into Settings > System > Advanced > eMMC Installer, and update the eMMC installation from there.