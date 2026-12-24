This is a mostly complete list of what I did between the December release and this one. It goes with the short notes in the [release itself](https://github.com/andr36oid/releases/releases).

***

### Season 4.1 - tested on: the usual ones

**THIS RELEASE MUST BE INSTALLED WITH THE [andr36oid SD flasher v1.1.1 or newer](https://github.com/andr36oid/andr36oid_sdflasher/releases).** the flasher downloads the image and the apps for you.

**check the [hotfixes repo](https://github.com/andr36oid/hotfixes), that's how I fix things between releases.**

**coming from the December release: you can update, your data stays.** on the console over Wi-Fi with the Updater, or with the flasher on a computer. **coming from October or older: back up your saves and flash fresh.** the card layout is different.

you found the bugs, I fixed them. this is the December release the way it should have been. I made the mistake of setting a release date - I'll be more vague from now on, too bumpy of a release :)

the biggest thing you'll notice: my launcher got the most updates this time around. look for layouts and color themes :)

**thank you to everybody who wrote an issue, sent a log or tried a test build.** most of this list started there. the feedback was invaluable, love you guys!

the big ones:

- **big game libraries work.** one game listed twice used to stop the whole search for games. now it doesn't, lists open at once, and I tested it with up to a million games. nobody needs a million games
- **faster start.** about half as many apps start in the first minute, and the launcher shows itself when its page is ready, ideally not half assembled
- **coming back from a game system is faster and dependable.** if the cleanup fails, the console tries again and then restarts by itself instead of hanging on the boot animation
- **the emulators got faster again.** Dreamcast most of all, and nearly every 8 and 16 bit system
- **PSP got better.** the sound in heavy games no longer stutters, and WipEout Pure (US) is on the optimization list now
- **Yasaburō got more looks.** new layouts, color sets, and compatibility with other themes
- **the apps are a separate download now**, because image and apps together got too big for GitHub

***

**launcher (Yasaburō):**

- libraries with tens of thousands of games scan, search and scroll like small ones. only what changed is read again
- the first time a library has more than 1,000 games, Yasaburō asks whether to attempt scraping metadata for a library this big: how many pictures, how fast, and when to look for new games. the same choices are in the settings
- PS1, Sega CD and Saturn games that are a single .bin without a cue show up
- files with capital endings show up (GAME.PBP). games called EBOOT.PBP take the name of their folder
- games in folders of their own that all have the same file name, like disc.gdi, are separate games now
- cards that keep everything in a "roms" folder (ROCKNIX for example) are found by themselves
- picture downloads slow down when a site asks for it and carry on by themselves later. a full card no longer stops them for the other cards
- game folders stay out of Android's photo and music lists
- the list you had open comes back first if Android closed the launcher meanwhile
- if you choose another home app, like Daijisho, it comes up after every restart now instead of falling back to Yasaburō
- the random game picks from your whole library, not mostly from its beginning
- search, options and B work the same in every layout
- the Start menu is the same in every layout and has every place in it. in the standard layout, hold START for it
- the settings are grouped by what you want to do, you can search them, and long explanations show in full
- 14 color sets
- a diary of what you played and when, for the pages that show it. it stays on the console, and you can switch it off or delete it
- music only plays when a theme brings its own
- letters for Cyrillic, Arabic script and kana in the search
- One-hand mode is gone. SELECT + START squeezed the launcher into half the screen, and hardly anybody did that on purpose
- Yasaburō wears a santa hat on the splash screen on this release. if that's not for you, switch it off in the look settings

**layouts and themes:**

- **the launcher supports other themes.** download them right on the console, or copy your own to the card
- the ones that worked before got a lot closer to the real thing: buttons, carousel, logo sizes, smoother lists. no longer experimental
- choose one of the theme layouts and it asks which theme you want. START has a "Theme" row to change it later
- your Android apps are inside the themes too, in the theme's own style where it has one
- three new layouts, marked experimental: Front page, Index and Boxes. tell me what you think
- Simple, Dashboard, Carousel (it was called Consoles) and Covers are no longer experimental. everything the standard layout can do works there with the pad
- the standard layout is called "andr36oid" now
- every layout tells you the way out: "Layout" is at the top when you press SELECT, and in the START menu of the theme layouts
- looks: your own colors, picture and font for a layout. you try one out first, and nothing is saved until you keep it

**games and emulators:**

- the light systems mostly ran at full speed already. for those, faster means a cooler console, more battery and quicker fast forward
- **Dreamcast, Naomi and Atomiswave:** Project Justice and GigaWing 2 about 1.5x, Marvel vs. Capcom 2 and Crazy Taxi 2 about 1.4x, Dead or Alive 2 about 1.3x, most others 1.1x to 1.25x. it needs less memory too
- big Naomi and Atomiswave games (Melty Blood, Neo Geo Battle Coliseum) no longer get closed by Android on 1 GB consoles. their first start takes a bit longer, once
- Dreamcast pictures fixed: Neo Geo Battle Coliseum's dojo, Blokpong's paddles, the barriers in Crazy Taxi 2
- the Flycast app finds the BIOS in your card's bios folder
- **PSP:** the sound in heavy games no longer stutters. GTA's walls and roads have their true colors, they were a bit too dark
- PSP: WipEout Pure (US) shows fewer pictures instead of running in slow motion
- PSP: God of War Chains of Olympus (Europe), Ghost of Sparta (Asia) and GTA Vice City Stories (US) are set to a steady 30 pictures a second. you can turn that off per game with "Force 30 FPS"
- PSP: Cross and Circle are no longer swapped in the God of War games and GTA Vice City Stories (US), and the SELECT combinations work there again. if you changed the buttons for one of these games yourself, your selection stays
- PSP: a cheat database is built in, and your own cheat.db is imported. everything arrives switched off
- PSP: a few speed hacks from DavPSP to try in the graphics settings, disabled by default except for one. my build is tuned so differently that most don't do much
- PPSSPP 2.0 got the same work where it fits
- **N64** needs about a fifth less CPU. Smash Bros, Diddy Kong Racing and Ocarina's market hold their speed more reliably
- **Nintendo DS** is back (melonDS). about half speed in most games, so don't expect miracles. the right stick is the stylus, R2 touches. if you install DraStic, Yasaburō uses that
- DS and 3DS: the same four screen layouts for both, and mouse mode works as the stylus
- PC Engine, Neo Geo Pocket, WonderSwan and Game Boy 1.5x or more, Mega Drive, Game Gear and GBA about 1.3x, NES and SNES about 1.2x, PS1 about 1.1x
- NES games are drawn sharp instead of with the blurry TV look. if you liked it: Core Options > Video > Blargg NTSC Filter > Composite Video. thanks for the report!
- rewind for the light systems: hold SELECT + L2. off by default. on 720x720 screens it's only there for NES and Game Boy
- RetroArch no longer hangs on a black screen when it can't load a game. it tries to throw you back to the launcher, and it says what's probably wrong: a damaged file, a missing BIOS, the wrong arcade set etc
- the save states from December that I tested still work
- Pocket Native no longer shows a notification when you have no 3DS builds

**subsystems (andr36oid Subsystem for Linux):**

- going in and coming back are both faster, and your cards are back sooner
- starting a subsystem right after a boot, right after coming back or right after choosing it no longer gets lost
- taking the second card out while a subsystem runs no longer loses the library
- SD2 is there as `/roms2`, also when it's an old ArkOS card
- custom mountpoints: you choose which folders of your cards a subsystem sees, in the subsystem app > Advanced > Games storage
- games you play in a subsystem and in Android sync their play stats, favourites and lists both ways
- images can have a folder of their own on the card, with your own tools next to them. your edits to `es_systems.cfg` are kept
- no more hiss while the volume is at 0, and no more short noise when a system starts or ends
- MustardOS: "Install" in its first-start menu should work, ports find their game files, and leaving it no longer turns Android's volume and brightness up
- dArkOS4Clone and ArkOS4Clone skip the setup wizard, they know your buttons already
- if a check fails, the setup says why, for example no internet or a server that doesn't answer
- DavOS works. it doesn't come with andr36oid, so bring your own image: put it on the games card and pick it like any other subsystem OS. I'd run the optimizer step, it converts the rootfs to EROFS, which starts much quicker. it works without, but I'd invest that time

**PortMaster:**

- ports on the second card start, in the subsystem too
- a port that can't start says so instead of ending on a black screen
- new ports show up without a full restart of the subsystem
- a half-finished PortMaster is no longer taken over, and a broken one gets repaired
- after a port in the native player both cards come back. they could stay unusable until a restart

**sound:**

- no more squeal from the speaker between switching on and the first sound (found on the R36S Plus, the G350 should be fine too)
- sound no longer stays off until a restart after something switched the speaker off
- Kernel Tweaks > "Keep the speaker amplifier on", for consoles that lose the first click after a silence. off by default, because the amplifier can hiss
- the setup tutorial asks what's wrong with the sound, tries one fix at a time and undoes it if you don't keep it

**sleep, speed and memory:**

- deep sleep no longer gets turned off by mistake on consoles that sleep well. if the check does turn it off, the switch says so and why
- battery drain in sleep fixed on consoles where "Wake on USB" was switched on an older image
- no more system restart when Wi-Fi comes back after a sleep (rare)
- about 30 MB more memory for Android, from a part of the bootloader nobody used
- the media services only start when something needs them, which frees a bit more
- on 2 GB consoles more closed apps stay in memory, so they reopen faster
- one Game mode with Off, Quiet, Steady and Max, instead of Game mode and Game Turbo side by side. the clocks no longer stay stuck after a game on a hot console
- GPU and memory overclock: choose between every start and until the next restart. if a start with it goes wrong, it's switched off again
- shutting down no longer runs into the kernel's time limit
- the boot animation can run at 30 frames, then the console starts a little sooner. it looks awful, so it's off by default (Kernel Tweaks)

**updates:**

- the Updater takes the image and the apps together, over Wi-Fi or from files on the console
- if the apps are missing after an update, the console tells you that they're still the old ones and how to get the new ones. it asks again at every start until they're updated
- an app you have open isn't replaced while you use it
- a slow download of the apps carries on instead of ending after an hour
- the Updater no longer offers the release you already have
- a slow first start no longer ends with "EASYROMS can't be opened"
- after the first start or an update, the console tells you while it's still getting your apps ready. it feels slow for a few minutes then, that's normal. as soon as the caches are compiled, it speeds up a lot

**consoles and accessories:**

- R36S with Panel 3: the garbled picture should be gone. Panel 2 and Panel 3 run at their original refresh rate again
- Soy Sauce clones: the battery counts as empty at 3.3 V now, like in the console's original software. at 3.5 V a half-full battery could switch the console off in a heavy game
- Soy Sauce clones: no more blank screen after switching the console off and right on again
- Soy Sauce Y3506 V05, batch 2601 and some of batch 2551: the speaker works with the "Batch 2601" files too
- Soy Sauce with the "Panel 5" files: the speaker's amplifier is switched on now. my files left that out. I don't have this console, so please tell me if it works
- BatleXP G350: the screen starts the way its own system does it, and the backlight no longer whines
- BatleXP G350: the right stick should go where you push it now. it's built in turned by 90 degrees and my files didn't know that
- R36 Ultra: the first sound after a silence plays
- new experimental profiles: R36 Max 2, R36T Max and Powkiddy RGB10 Max 2. I don't have these, so tell me how it goes
- swap X and Y for each stick, for consoles where left and right move up and down
- some USB Wi-Fi sticks have no MAC address of their own and couldn't connect. they get a fixed one now. I have none here, so please tell me if yours works
- unplugging an RTL8188EU stick no longer makes the console restart
- internet from your PC over the USB cable
- the USB page says "Connected to a computer" instead of "Nothing is plugged in"

**SD flasher:**

- puts the image and the apps on the card together, and also takes both from your computer
- "Show all drives" on Windows finds cards that Windows' own list misses
- more original DTBs can be converted: consoles without analog sticks, and screens without a named power supply
- keeps the refresh rate your console came with

**known:**

- the first start after the update takes longer than usual
- with a second card in the console, starting straight into a subsystem starts Android first, so that the games on that card are there. take the second card out for the quick start
- if you had turned deep sleep off yourself, look at the switch once after the update, it might reset
- PPTP VPN was removed to save memory. it's old and insecure, use L2TP/IPSec or a VPN app instead
- if you copied a boot file to your card by hand (a test file from me or a converted one), the Updater refuses the update, because it can't tell which console you have. use the flasher then
- clones without headphone detection can't switch between speaker and headphones by themselves. there's a Kernel Tweak to keep both on
- some RTL8723BU Wi-Fi chips lose their connection and only come back after a restart. I'm working on it
