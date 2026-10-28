The release notes we posted on release were rushed and incomplete. 
This is a - mostly complete - list of things we did between the Spring and October releases.

These release notes are in addition to the ones in the [release itself](https://github.com/andr36oid/releases/releases/tag/andr36oid-2026-10-24).

***

**THIS RELEASE MUST BE INSTALLED WITH THE [andr36oid SD flasher](https://github.com/andr36oid/andr36oid_sdflasher/releases).** the flasher downloads the image for you.

**check the [hotfixes repo](https://github.com/andr36oid/hotfixes), that's how we fix things between releases.**

andr36oid is Android (LineageOS 18.1) for the R36S and a pile of RK3326 clones. one image, it figures out which console it's on and sets itself up. this is the first public release since March and the biggest one so far, so the list is long. the big stuff is at the top.

the big ones:

- battery shutdown fixes. the console doesn't turn itself off anymore while it still has plenty of battery
- way more clones supported. if yours has issues, send us a problem report (your first boot will always generate one. if you can find it on easyroms or boot, please always include it in issue reports)
- the whole UI got reworked for the controller. mouse mode is still there and a lot better, but you shouldn't need it day to day
- faster. the system is compressed EROFS now, apps start roughly twice as fast and it boots faster too. RAM is a lot less tight, so "app not responding" and crashes shouldn't be a normal thing anymore
- USB Device Emulator: plug the console into a PC and it can be a controller, keyboard + mouse, USB stick, CD drive, sound card or network adapter. **alpha, might be buggy**, and what works depends on how your clone wired its USB port. I've already installed a computer using the R36S as the boot drive, mouse and keyboard at the same time
- play touch-only games: an integrated gamepad-to-touchscreen mapper lets you assign a joystick and buttons to a screen region, and directly use them to interact with an on-screen element
- eMMC install: put andr36oid on a clone's built-in storage and boot without a system card. **beta, read the eMMC section**
- new launcher: Simple UI if you mostly want your apps, Daijishou if you want your games by system. pick in setup. **warning: initial emulator setup only runs if you pick Daijishou here. if you pick SimpleUI, the console will behave like previous versions and expect you to set it up yourself. If you want to emulate, always choose Daijishou. It does not prevent you from still using SimpleUI later from Settings, or by launching it from Daijishou.**
- overclock everything: screen refresh rate, CPU, GPU, RAM
- performance overlay with your game's real FPS and a bunch of other stats
- new power menu where you can see and close running apps
- Kernel Tweaks: all the hardware knobs in one place, and you can share your settings as a profile
- completely redesigned notification center. press Fn+Y anytime to open it for quick shortcuts. if you use overclocks (and other features), they will be added into that menu when you first turn them on so you can quickly toggle them. it is lean when first starting to use the system. if you are playing music, media controls also show up here.

apps:

- the first start asks which extra apps you want. they install offline from the card from an "AUTOAPK" partition that gets deleted during the second boot. *If your console keeps showing the "removing first boot partitions", it is indicative of a failing or fake capacity SD card you should test with h2testw.*
- setup shows each step, a progress bar with the time left and what the card is doing. if it gets interrupted, it carries on after a restart
- button tutorial and a much bigger Quick start guide (clones, batteries, controllers, emulators, heatsink mods)
- Music, based on [D-PAD Player](https://github.com/jbriones95/D-PAD-Player), with 11 CC0/public domain Lo-Fi tracks to try it with
- big optional app pack, choose which you want during first setup
- Universal Installer for APK/XAPK/APKS, TextPad by maxistar for text files
- drop APKs into `EASYROMS/apk` and they get offered for install at startup
- optional Gamepad keyboard with stick typing. the Android TV keyboard is still the default and shows button hints now. the UI is also redesigned.

USB Device Emulator (alpha):

pick a task in the wizard (PC setup, controller, drive, network, sound card, keep-PC-awake, macro pad, console link) or go Custom and mix them.

- controller: Xbox 360/XInput or a plain USB gamepad. also Switch, DualShock 3, GameCube adapter and original Xbox modes. DualShock 4 mode works on PCs and some other hosts, not on a real PS4
- keyboard and mouse: full keyboard with US, German and French layouts, mouse on the sticks and buttons
- auto-type: put a text file in `EASYROMS/type` and the console types it into the PC. preview first, pick a speed, stop any time
- macro pad / media remote: key combos as profiles, playback and volume, and a mouse jiggler
- USB drive: share EASYROMS, the other SD card or the eMMC. anything the running system needs can't be shared
- disc and disk images in `EASYROMS/isos`: ISOs show up as a CD/DVD drive, .img files as a USB drive, small ones as a floppy. EASYROMS stays usable on the console meanwhile, and you can swap discs mid-session
- writable virtual drives (FAT32, exFAT, NTFS, ext4) with check, repair and delete. .qcow2/.vmdk need converting to .img first, the app tells you
- sound card: PC audio comes out of the console's speaker or headphones
- soundboard: plays clips into the PC as a microphone. 12 included, add your own in `EASYROMS/soundboard`
- USB network to a PC or another console (NCM or RNDIS), with help for Moonlight and Game Boy/GBA link. no internet sharing
- screen off during a session: Select + R1 turns it off, Start + Select turns it back on, holding Start + Select ends the session *screen off is problematic right now, set the brightness to minimum with Fn+VolDown*

*This feature is experimental and the UI and some modes have bugs. Nothing here should break your console.*

launcher:

- Simple UI is the new app-focused home screen. Daijishou is still there for games
- Daijishou comes set up: systems, folders, emulators, artwork, and shortcuts to the apps you picked (if you picked it during setup)

games and emulators:

- RetroArch with a lot more cores. PPSSPP is preselected in setup, you can skip it
- N64 with Mupen64Plus-Next, Saturn with Yaba Sanshiro by pirry. standalone Mupen64Plus AE, Flycast, EasyRPG, Lemuroid and Moonlight
- FBNeo, MAME 2003-Plus and NeoCD for arcade and Neo Geo. also C64, Vectrex, DOS, Amiga, MSX, ZX Spectrum, PICO-8, Doom, RPG Maker 2000/2003, SuperGrafx, Virtual Boy, Pokémon Mini, Game & Watch, Atari 5200, Intellivision and Videopac
- free games on a fresh card: Freedoom, Tobu Tobu Girl Deluxe, uCity, Libbet, RHDE, Thwaite, 2048. setup offers Android games too: TetrisLite with our own Korobeiniki arrangement, Frozen Bubble, AnarchRE, Andor's Trail, Luanti with 15 games and more
- BIOS files go in `EASYROMS/bios`, Emulator files shows what's missing
- every bundled emulator comes with button maps and settings for this hardware. in RetroArch A confirms and B goes back
- less audio lag, and one frame less input lag for NES and Game Boy in supported cores
- sharp bilinear, exact 3x Game Boy scaling, CRT/LCD shaders, offline cheats. `Game tips.txt` covers games that need special settings

controls:

- Settings > Controls has everything: mapping, calibration, controller test, mouse mode, touch controls, external controllers
- button mapping profiles. it won't let you save a mapping that locks you out
- stick calibration that survives a restart
- Settings > System > Kernel Tweaks: sensitivity for each stick, 100% is normal
- Settings > System > Kernel Tweaks > Controls and sound: flip axes or swap sticks for clones that wired them wrong. Switch sticks off for a missing or dead stick that makes ghost moves
- D-pad mouse on consoles without sticks
- per-app touch layouts with an on-screen editor, shareable through `EASYROMS/touchmap`
- button check: see which buttons your console really has, bind the extra ones. consoles without Fn can use Start + Vol-, Start + Vol+, L2 + R2 or a combo you record
- rumble strength. consoles without a motor don't pretend to have one, as long as the DTB doesn't claim there is one (this is the case on original R36S)

kernel tweaks and performance:

- Settings > System > Kernel Tweaks: sleep, CPU, heat, memory, storage, USB power and sound, with a green, yellow or red dot on each. green is safe, yellow is worth a try, red is at your own risk
- Export profile / Import profile: profiles go in `andr36oid-ktprofiles` on BOOT, EASYROMS or Download. import shows what changes first and warns if it's from a different console
- if a tweak stops the console from starting, tweaks pause after two failed starts
- Battery saver, Balanced or Performance, also per app
- **experimental** CPU up to 1.51 GHz, GPU 600 MHz, RAM 924/1032 MHz, CPU undervolting. all of it resets on restart, so you can't get stuck
- compressed memory size and packing change without a restart *this seems to not apply on some or all consoles at the moment*
- snappier menus: short CPU boosts on button presses and app starts, full clock while booting
- Settings > Performance overlay: game FPS, CPU, GPU, RAM, temps, battery, SD card. pick each reading, layout, colours and update speed with a live preview
- Game mode: mutes notifications, holds memory speed, can switch profile and close background apps

networking and accessories:

- more USB Wi-Fi and Bluetooth adapters, including Wi-Fi 6. over 40 MB of storage in this build goes to wifi/ethernet/bluetooth drivers.
- USB Ethernet and phone tethering (newer iPhones too), DHCP or static IP
- more USB modems, including the ones that show up as a CD first
- DualSense, newer Xbox/8BitDo/GameSir and more Nintendo pads. battery levels show, Bluetooth input lag is lower
- USB tree viewer, and a USB check that tells you why something isn't working
- file transfer and adb over USB on supported hardware
- netplay guide for Wi-Fi or hotspot

battery and charging:

- battery percentages make a lot more sense now
- warnings at 30, 20, 15 and 5%, and a last one at 3%. they don't take the controls away from the game
- Settings > Battery > Low voltage note: "CPU may be throttled" in the corner while voltage is low. there's no real throttle signal to read, hence "may". on by default
- Settings > Battery > Battery details: voltage, current and a 24-hour graph. set your battery's capacity or measure it
- charge limit between 60 and 90% if your console lives on the charger
- charging current from 500 mA to 3.5 A. your board or charger might not actually deliver that
- Settings > Battery > Battery details > Charging diagnostics: live diagram and a plug test that shows where the charger stops being noticed
- light sleep and per-step deep sleep settings for consoles that don't wake up right. if one hangs, a watchdog restarts it and keeps a log
- screen turns off after 10 minutes idle, also while charging

display:

- pick between the refresh rates your panel has. lots of panels run closer to a real 60 Hz now by fixed timings (when DTBs claim 58.85Hz, for example)
- panel overclocking: add your own rate, preview it for 5 seconds, and if you don't confirm it goes back after 15. the smoothness test shows whether frames actually make it to the screen, a picture showing up doesn't prove that. one of my G80C Panel8 clones runs flawlessly at 215Hz. However, we had reports from a Panel 4 user who used 144Hz, which damaged their screen permanently through a backflight flicker (likely the screen is not correctly syncing its timings anymore). My own Panel 4 is kept at a conservative 90 Hz and has developed no issues during the dev cycle, but YMMV. all on your own risk. testing a specific timing will likely not cause any trouble, and the UI will revert to the previous refresh rate after 5 seconds when previewing, so don't touch anything if the screen shows garbled. if it doesn't return from this state, press reset. leaving it on a glitch can damage the screen.
- black frame insertion at 100 Hz and up
- Night Light, Extra dim, lower minimum brightness, and the slider reaches full brightness now
- accent colours, retro UI sounds, boot animations (Retro, Orbit, Signal, Cartridge, Windows XP)
- Settings > Display > CRT effect: old TV switch-on and switch-off animations. off by default, **experimental**
- status LED colours on boards that have one. portrait apps stay upright, square screens get proper layouts

clones:

- one image for the R36S family, R36S Plus, R46H and R50S, plus the Diium D-28S and BatleXP G350 - there is no seperate release zip anymore, and you don't even need to download it (the flasher will do it for you)
- G80C / G80CA / G80D with panel 8 and the R36S V12 variant 1 with panel 8 aren't experimental anymore. other V12 variants, RX6H and Kinhank K36 have their own profiles
- experimental profiles for R36S V21/V22/V30, Y02/Y07, EE and Soy Sauce clones, R36 Max/Ultra, S600, R39 Max, T16 Max, XF35H/XF40H, K36S and R36T. two consoles sold under the same name can be completely different inside, so no promises
- if your profile looks like it's for another board, you get a `dtb-hint.txt` on BOOT telling you what to try
- fixes for dead or reversed sticks, speakers, headphone detection, charge LEDs and screens that stayed black after sleep. the D-28S got its USB-C port and sideways screen sorted
- built-in RK915 Wi-Fi where the board has it, R36 Ultra RGB light (*both of these apply to the R36 Ultra, which I heard is buggy right now. wifi connects, but doesn't stay connected. we are working on ironing this out, but will likely need to buy a console first)
- under 1 GB RAM gets a warning at startup (two of my clones were well hidden 512 MB ones, and only this reliably tells me that now)

storage and SD cards:

- no separate resize boot on a fresh card anymore. Android gets at least 16 GiB if the card is big enough. the flasher allows you to customize how much of it goes to android and how much to EASYROMS. I would highly recommend having at least 8GB of EASYROMS for a future update that will need it for a specific feature.
- SD card check: speed test, make and model, fake card detection. the long test can pause and carry on after a restart
- Free up space finds old save states, caches, screenshots, installers and duplicate ROMs. you see the list before anything gets deleted, multi-disc games are left alone
- sdcardfs instead of FUSE, so file access costs less CPU. FUSE is still in Kernel Tweaks if an app has trouble
- fixed EASYROMS going missing on consoles with eMMC, and second slot cards hanging at boot or after sleep
- ROM artwork doesn't end up in Gallery or Music anymore

eMMC install (beta):

- Settings > System > eMMC Installation (beta). **this replaces the stock system, its games and settings. if the final loader write fails, the console might not start, not even from an SD card. on eMCP consoles, getting it back may mean soldering or may not be possible. you are on your own**
- it backs up the whole stock eMMC first, tests starting from the SD card and from the eMMC before the last step, and reads back every write to check it
- apps and data on the eMMC, or on an SD data card in either slot
- update an eMMC install from a newer andr36oid SD card and keep your stuff, or restore stock from the backup (from the SD install or from recovery)
- Settings > System > Built-in eMMC: health, wear, read speed test, full or per-partition backups
- Advanced mode writes other images (.img, .gz, .zip, .xz) to the eMMC. **untested with other systems, the wrong loader can brick it - BE SUPER CAREFUL, an eMCP brick is mostly unrecoverable**

saves:

- save backups: manual, daily or after each game, to internal storage, EASYROMS or a USB drive. restore compares first and backs up anything newer before overwriting
- PSP save states over 16 MB only go in the daily backup, to spare the card
- optional Syncthing sync with a PC, phone or another console. off by default
- continue your last game with the Continue tile, Fn + A or the power menu. it loads your normal save, not a save state

play time and parental controls:

- a week of play time, most played apps, optional break reminders
- PIN-protected limits, rest hours, allowed and blocked apps. only counts screen time, not time in Settings, and can turn the console off when time's up

recovery and flashing:

- images are .img.xz now with a SHA-256 file. Windows doesn't ask to format the Android partitions anymore
- our own recovery, built with the console's own kernel and settings, so sideways screens and eMMC data cards work. use the Fn recovery button, or put `recovery.txt` on BOOT if your console doesn't have one. adb, sideload and USB drive sharing ***SHOULD*** work in there too
- hold Start + Select at power on for a safe start without tweaks, Magisk or hotfixes. hold Select for the boot log
- hotfixes: `.fix.zip` files go in `BOOT/hotfix` or `EASYROMS/hotfix`, results under Settings > System > Hotfixes. the flasher can install them for you
- less logo flicker and a bootloader memory update that helps clones with two RAM chips (i.e. soy sauce)

stability and fixes:

- A + B + X + Y saves a problem report to BOOT. Wi-Fi names, accounts, game names and serials are stripped out. if your clone isn't fully supported, this is what we need. the system also tries to always generate one on the first boot. if you report an issue, attach as many reports as you have.
- logs survive crashes, failed starts and sleep hangs
- screen recording at 30 fps with Fn + R2. h264 hardware video encoder was enabled in the kernel, no more green video, scrcpy via adb too
- 30 volume steps, quieter low headphone levels, and Maximum volume in Kernel Tweaks for clones whose speakers distort
- Magisk 31. a Magisk app update rebuilds root to match on the next start. it works only after it is first activated by starting the magisk app once.
- the clock tries to keep more accurate after the battery runs flat (still no RTC but what can you do)
- new kernel Linux 4.19.325 with CIP fixes, newer exFAT driver, lots of GPU, USB, Bluetooth and Wi-Fi fixes. backported EROFS from linux 5.15 for storage compression.

translations:

- For our andr36oid custom UIs: German, Spanish, French, Indonesian, Japanese, Polish, Portuguese, Russian, Turkish, Simplified Chinese and Korean (AI translations)
- RetroArch menus work in those languages without downloading fonts first



