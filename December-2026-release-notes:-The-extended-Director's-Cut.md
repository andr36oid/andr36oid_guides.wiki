This is a mostly complete list of what I did between the October and December releases. It goes with the short notes in the [release itself](https://github.com/andr36oid/releases/releases).

***

### December 2026 - tested on: R36 Ultra, genuine R36S (Panel 4), Diium D28-S, R36 Max, R36 Plus, V12 Clone, R36XX, G80C Panel 8, XU10 (last release + patches), R36S Ultra X (last release + patches)

**THIS RELEASE MUST BE INSTALLED WITH THE [andr36oid SD flasher v1.0.0-alpha3 or newer](https://github.com/andr36oid/andr36oid_sdflasher/releases).** the flasher downloads the image for you. older flashers write Android without a game system.

**check the [hotfixes repo](https://github.com/andr36oid/hotfixes), that's how I fix things between releases.** every hotfix for the October release is already in this one, you can delete the old ones from your card.

**coming from the October release: flash it fresh.** the card layout changed (there's a new partition for the game systems), so there's no update path from October. **back up your saves first.** even if you're on a test build and could update, a fresh flash now is a really good idea: future updates expect the setup this release puts on the card, and some things, like the game system's own partition, only the flasher sets up. after that, updates install from the console (andr36oid Updater, over Wi-Fi).

**SjslTech made a video about this release:** https://www.youtube.com/watch?v=XeTgGqQ9Sqg

**get an NVMe heatsink.** not because it's dangerous without one, but to keep your frame rate:

- heavy games, especially on Vulkan, get the RK3326 to its throttling point within seconds. then the console slows the CPU and GPU down and your frame rate drops
- my one console with an NVMe heatsink runs about 20 C cooler than all my others. it doesn't throttle for me even over hours of testing, as long as it isn't lying flat. no holes drilled
- about $2: a thin NVMe heatsink and a thick thermal pad. put it on the RK3326 and close the console. the thin ones fit in the frame without extra mounting, the pad holds it. to be extra sure, let the back plate press on it with a piece of cardboard or add a dab of hot glue
- I've run mine like this for months

the October release was the "make it stable" one. this one is the "make it fast and make it do more" one. I wanted it *really* polished, and I'll be honest, I probably hyperfocused on some stuff I didn't need to. the list is long again, so the big stuff is at the top.

the big ones:

- **andr36oid no longer ships with Daijishou or SimpleUI.** this is my very own launcher, Yasaburō, bespoke for andr36oid, and I think you'll find it combines the best of both worlds.
- **andr36oid Subsystem for Linux.** run a full Linux handheld system (dArkOS, dArkOSRE, dArkOSen, dArkOS4Clone, ArkOS4Clone, ArkOS or, experimentally, MustardOS) right next to Android, on the same card. Android lets go of the screen and the GPU, Linux takes over, and when you leave you're back in Android. that's EmulationStation and PortMaster on your andr36oid console. details below
- **new kernel: Linux 5.10** (thanks djparentx), with **Vulkan**. a much newer Rockchip base, much newer graphics drivers, plus a lot of my own patches to make it work with Android and every console I support. Vulkan in PPSSPP and other heavier emulators is a huge deal on this chip
- **our own emulator builds.** PPSSPP, Flycast, the N64, PS1, SNES, 32X and Saturn cores and the new 3DS core are now built by me for this exact chip, with changes in the emulators themselves, not just settings. N64 and PSP got way faster
- **Nintendo 3DS.** new system. very experimental, memory is the limit, but it runs real games, and well at that. there's also **Pocket Native**, a custom build that turns a 3DS game into a native program for the console, right on the console
- **faster everywhere.** faster start-up, much less memory used when idle, the consoles throttle later and the GPU finally throttles too
- **Remote Control**: your console in a computer's browser on the same Wi-Fi. screen, sound, buttons, files, a root terminal. it's essentially reverse Moonlight
- **updates over Wi-Fi.** the new andr36oid Updater installs new releases and hotfixes on the console itself. because of it I expect to release more often, with far fewer fresh flashes, and future updates keep your data. that's why flashing fresh this one time is worth it
- **new bootloader**: every console now starts on U-Boot 2026.10 mainline, a custom port for andr36oid

***

**Linux game systems (andr36oid Subsystem for Linux):**

- Settings > System > andr36oid Subsystem for Linux. it walks you through everything
- the flasher puts one game system on its own partition (it's called LINUX now). more systems can live on your games card as image files next to it, and the console can download, install and update them itself. only the flasher can add the partition, the console can only update or replace what's on it
- you don't have to pick the game system by what hardware it supports: it runs in a container, and andr36oid hands it the controls the way an R36S has them. MustardOS is the exception, see below
- I recommend one of the dArkOS variants. ArkOS, ArkOS4Clone and MustardOS only come if you ask for them. MustardOS only runs on 640x480 screens (it's the unofficial R36S port)
- your EASYROMS card shows up inside as `/roms`. consoles without a games partition use internal storage
- hold Fn + Start to get back to Android from anywhere inside, or just shut the system down from its menu
- start straight into a game system: you can pick what the console starts into, Android or a game system. it goes from the logo to EmulationStation without starting Android first. hold START while the console starts to get the other one, once. if a game system fails to start twice, the console starts Android and tells you why
- switching into a game system is quicker now: the system stays prepared in the background (there's a switch for it in the subsystem settings)
- brightness and volume carry over both ways. Android ignores the brightness a game system starts with; what changes after that carries back
- if the screen doesn't come back to Android after a session, it now recovers by itself
- volume keys, sleep, controller hotplug, USB drives and the second card slot all work inside a session
- "Confirm with A" in the subsystem settings switches dArkOSen's buttons the same way its own A/B switch does
- the subsystem app has a "Boot logs" page that tells you in plain words how the last starts went and where a failed one stopped
- when a system, port or game doesn't start, you see what didn't start, why, and what to do about it, instead of landing back on "Ready". a missing port, PortMaster, core or game file each get their own reason, in every language
- background systems: small Linux systems (OpenWrt for example) can run in the background next to Android with their own memory and processor limits. nerd stuff, 5.10 only
- **never update a game system from inside it.** the console warns you about that before the first start. let the console do it
- set your performance profile and overclock in Android *before* you enter. the game systems don't apply their own on this kernel
- a game you start in a game system's RetroArch from andr36oid uses the same saves as andr36oid's RetroArch
- the game system you picked in the flasher is the default from the first start, MustardOS and ArkOS too
- pressing Play right after switching the game system no longer gets lost
- a start waits for a running list sync instead of failing
- plays and play time count again for games started inside a game system
- your games card no longer goes missing in Android after you come back from a game system (it showed as "unmountable" until a restart)
- the console only offers released versions of a game system, never pre-releases
- MustardOS: the pad works, and holding Fn + Start for 2 seconds gets you back
- MustardOS on clones: the volume keys work too (they're wired differently on many clones, so andr36oid passes them on the way MustardOS expects)

**PortMaster:**

- ports start from the game system, as before, that's the default and the one I recommend
- "Ports - andr36oid native" runs a port without starting the whole game system. **experimental.**
- where there's enough free memory (hello 2GB RAM models!), Android stays frozen in the background while a port runs, so getting back to Android is quick instead of a full restart of Android
- a port can ask for Vulkan through the open Mali driver. very experimental. consoles that can't do it say so and stay in Android
- hold Select + Start for two seconds, or press the power key, to leave a native port
- PortMaster on a brand-new card: dArkOS and its relatives only bring PortMaster's installer, so the first time you pick PortMaster in Ports it installs itself. start it again when it sends you back to Android.

**kernel and graphics:**

- one image: Linux 5.10 with Vulkan. this is the only image I publish. the 4.19 kernel is still built, but not published any more. if no issues arise from the kernel switch, next release will drop 4.19 entirely.
- Vulkan driver from Rockchip's newer Mali release, plus the newer OpenGL ES driver
- RetroArch draws with Vulkan, and the shaders (sharp bilinear, CRT, LCD) come in Vulkan versions too
- Settings > System > Kernel Tweaks > "Draw the interface with Vulkan": Android's own UI drawing goes through Vulkan. it costs extra memory, so it asks first. off by default
- **the GPU never throttled on 5.10 because of a driver bug**, so the CPU had to slow down for both. fixed
- smart capping: while a game is held back by the CPU and the CPU is held back by heat, the console lowers the GPU and memory clocks so the heat budget goes to the CPU. it gives them back once that's over. on by default (`setprop persist.andr36oid.smartcap off` turns it off, for the nerds)
- Kernel Tweaks > "Graphics speed check": how often the GPU decides its frequency scaling - lowered to 30 ms now instead of 100, so it ramps up quicker after idle or quiet scenes
- Remote Control streams the screen through the chip's own H.264 hardware encoder
- new bootloader, U-Boot 2026.10.
- the CPU no longer jumps to full speed for every tiny wake-up while idle
- a few kernel hardening options that slowed down every app start are off on every console

**games and emulators:**

- **PSP: our own PPSSPP build**, tuned for the RK3326. new installs get the fast settings (Vulkan, IR JIT, hardware skinning, auto frame skip). games start faster after the first time (God of War on the Ultra: 11 s -> 4 s)
- PSP: **PPSSPP 2.0** is there as a second app, next to the normal one, with its own saves and settings. experimental. likely worse than the old one, but who knows with some games?
- PSP: **Deadstation**, a new experimental Vulkan core for RetroArch, made from PPSSPP. tested: God of War
- **N64: our own build of the Mupen64Plus-Next core**, tuned for this chip. tested in their demos and in gameplay on hot consoles, see the table at the bottom
- N64: **Paper Mario runs at full speed on the R36 Ultra now** (in my castle test). it copies every frame back into the game's memory, and on this chip that copy ate half of each frame. it starts that copy and finishes it later now, so the game spends much less time waiting.
- **Dreamcast: Flycast is our own build** for this chip and draws with Vulkan. it got about 1.2x faster in Dead or Alive 2 fights over this cycle. some games get their best settings by default: Dead or Alive 2, Crazy Taxi 2, Soul Reaver and Marvel vs. Capcom 2. none of these run full speed, but the heaviest games make the best optimization targets, and that trickles down to the rest
- Dreamcast: **Deadcast**, a new experimental core made from Flycast. tested: Dead or Alive 2 fights, about 1.5x over Flycast. not the default, pick it in RetroArch
- new cores: SwanStation (PS1), and Flycast with Dreamcast, Naomi and Atomiswave as systems. plus a lot more cores in general, trying to match what dArkOSen ships
- **3DS: new system**, with our own build of the Azahar core. put your `boot9.bin` in the bios folder for encrypted games. most 3DS settings are in RetroArch's Quick Menu > Core Options while a game runs (CPU, system, audio, graphics, layout, input, storage). frame skip is on by default: when a game is too slow, the core leaves out pictures so the game itself runs faster. looks less smooth, sounds better. L3 + R1 switches the screen layout. the crackling sound is gone
- PS1, SNES (Snes9x 2010), 32X and Saturn cores are our own builds too: PS1 with stronger compiler settings, Snes9x 2010 with the threaded renderer, 32X with the SH2 recompiler, Saturn with stability fixes
- Snes9x 2010 no longer crashes two seconds into every game
- PS1: about 30 games load faster by default (fast disc loading, only where I checked it doesn't break the game). Crash Team Racing, Medal of Honor and Spider-Man get into the game noticeably sooner
- Saturn: Yaba Sanshiro 1.6.4 by pirry. rotating backgrounds no longer crash the core. **save states** in the Saturn core, experimental, keep saving in the game too. an old Saturn core from RetroArch's downloader gets replaced by ours, your old file is kept
- RetroArch: **hold SELECT + R2 to fast forward**. the L3 toggle is still there
- before the console goes to sleep, and once more when the battery hits 5 %, it asks RetroArch to make a save state of the game in front. keep using the game's own saves too
- if you installed PPSSPP or another bundled emulator from F-Droid yourself, setup now swaps it for ours and carries its settings and saves across. before, you had to uninstall it first
- `chdman` is on the console, if you want to turn disc games into CHD files there
- free game for testing Vulkan: Extreme Tux Racer for PSP (set PPSSPP's graphics to Vulkan)
- 3DS: A Link Between Worlds no longer crashes, and the top screen no longer flashes the bottom screen's picture
- 3DS: frame skip turns itself back off once the game keeps up
- 3DS: less memory used after loading a save state
- Dreamcast: no on-screen touch pad over the start of a game any more
- PS1: the sound runs on its own thread

**Pocket Native (3DS, experimental):**

- [Pocket Native](https://github.com/whovian64/pocket-native) recompiles a 3DS game into a native program. Custom fork of the app for our CPU and RAM amount.
- **in some games it's a lot faster than the emulator**, about 2x or more: Donkey Kong Country Returns 3D, Kid Icarus: Uprising, Professor Layton and the Miracle Mask, Paper Mario: Sticker Star. **in others it's slower**: Star Fox 64 3D, Ace Combat: Assault Horizon Legacy, Super Street Fighter IV. so it's a choice per game, and the emulator stays there for everything without a build
- a build can be made on the console itself. it takes hours, and a console with too little memory says so before it starts. a phone (the official Pocket Native app, 4 GB of RAM or more) or a PC is much faster, and builds you put on the card from there are picked up by themselves
- builds wait in a queue that survives restarts, can run overnight on the charger, slow down when the console is hot and pause below 20 % battery. games with the same code share one build
- in a built game: L3 + R1 switches the screen layout per game, hold SELECT + R2 fast forwards, 3DS cheats work, and 3DS saves from Checkpoint and JKSM backups on the card can be imported
- cancel a build and its work files are deleted right away, pause keeps them for later
- the time left starts from the build time measured for that game, and the console remembers how long its own builds took
- a broken or half-copied game can be repaired, builds check free space first

**Remote Control:**

- **Remote Control**: the console in a computer's browser on the same Wi-Fi, in near real time: screen as video, sound, buttons, keyboard, clipboard, files. off until you turn it on in the app, and the app only shows up once the console has had a network. you get a code to type in, or set your own PIN or password. HTTPS is optional
- **root terminal** in the browser: bash, the GNU tools, htop, btop, Midnight Commander, fastfetch, tmux, byobu + the apk package manager from Alpine Linux. turn it on in the app first for it to show up in the web page
- file manager with uploads that continue after a dropout, whole folders, and files you drop anywhere go to their system's folder (BIOS files go to bios). missing BIOS files are listed
- processes, logs, apps (drop an APK on the page and it installs after a yes on the console), saved commands, live graphs, close background apps
- turn the console's screen off and run Android at up to 1080p in the browser, scaled from half to double. 1080p is a bit too slow for real use, tho. 720p works well.
- a separate screen for the browser, any size, with windows if you want them, while the console keeps going on its own
- **SSH and SFTP**, SSH keys only, off by default

**updates and hotfixes:**

- **the andr36oid Updater** (under Settings > System) finds new releases on GitHub, downloads and installs them. stable or beta channel, with a clear warning before you switch to beta
- downloads carry on by themselves after a Wi-Fi drop or a restart, unless you paused them
- it checks the free space first and offers the storage cleaner if there isn't enough. the installed image is deleted after a good start.
- a failed update can be retried, downloaded again or removed, and a refused update says why and what to do next
- "Install from a file": install an image (.img.xz, .img.gz or .img.zip) you copied to a card or downloaded yourself, older versions too (downgrade). going back many versions is untested. for people who want to update on the console but have no Wi-Fi, or who can't run the SD flasher.
- the full-screen install progress shows the release name, speed and time left
- the console applies hotfixes from its own copies early in the start and reads the cards in the background, which makes starts a bit faster

**speed and memory:**

- much less memory in use when idle, around 400 MB on the R36 Ultra with Wi-Fi on, and even less without (~350). unused Android services are gone, and Bluetooth, the keyboard and 32-bit app support only start when something needs them
- start-up is a good chunk faster, and so is coming back to Android from a game system
- Kernel Tweaks > "Speed up apps while charging": while the console sits on the charger doing nothing, it prepares the apps you use so they open faster. on by default
- Game Turbo raises the clocks for the game in front (clocks only, on by default) and no longer gives up when the game takes a moment to come up
- Kernel Tweaks > Experimental: an exact frame counter for the overlay, background memory compaction and an app freezer. each one off by default due to lack of testing.
- Kernel Tweaks > "Faster memory while starting": runs the memory faster while the console starts. off by default. this speeds up boot even more, but may be problematic with some clones.
- more memory for apps: the kernel keeps a smaller reserve
- settings apps you left open close themselves after a minute in the launcher, to free memory
- consoles with Wi-Fi start sooner: Android no longer waits for a USB mode change that never comes
- Android prepares every app's folders once at start instead of twice

**system:**

- new text face everywhere: Atkinson Hyperlegible Next, easier to read on small screens. Cyrillic stays in Roboto
- our apps are translated into 15 languages now (AI translations). 360 texts that were still English are translated too
- Settings: Display and System no longer hide half their rows under "Advanced", rows are grouped in sections
- hidden settings: last row of Developer options. pages hidden because your console seems to lack the hardware can be shown from there, and hidden again
- L2 and R2 scroll a whole page in lists
- optional boot sound, off by default (Settings > Sound > Power on sounds)
- hold HOME + START for 5 seconds: closes a frozen game and takes you home
- the boot screen warns you when Android's data can't be loaded, and when the card layout changed
- Card check shows the card's size the way it's printed on it
- the touch controls editor no longer closes when the game grabs the screen
- the console unmounts its data cleanly when shutting down
- the Wi-Fi tiles in quick settings show on consoles with a built-in Wi-Fi chip
- the power menu's graphs no longer leak memory every time they update
- a screen recording that fails to start no longer takes the status bar down with it
- the status bar no longer crashes when the battery estimate arrives late
- Settings: the home page no longer jumps back to the top, the focus tick plays there too, and search lists each console app once
- panel overclocking no longer says saving failed when it worked

**network and accessories:**

- the hotspot keeps the console's address, so things that connect to it find it again
- Kernel Tweaks: "USB tethering fix for some phones", for tethering that connects but doesn't load anything. off by default
- Kernel Tweaks: Wi-Fi wake wait limit, and a switch for radios off at start
- Game mode: "Wi-Fi off in games". saves battery, Wi-Fi comes back in the launcher, and stays on while Remote Control or the hotspot need it
- more USB Wi-Fi adapters, including RTL8852AU/BU/CU (Wi-Fi 6), RTL8723DU and RTL8822CU, plus missing firmware for some Wi-Fi and Bluetooth adapters. USB Ethernet and serial adapters load on 5.10. fake CSR Bluetooth dongles work. unplugging a Bluetooth adapter no longer crashes Bluetooth
- Bluetooth for USB adapters only runs while an adapter is plugged in
- network reset in Settings works

**storage and saves:**

- Free up space can shrink your PSP games (ISO to CSO, the original only goes after the copy was compared byte by byte), finds broken games, shows space by system, biggest first, and cleans old updates, caches and leftovers. deleted files free their space at once
- eMMC data cards: Android shouldn't fall back to internal data when the card is missing, and the countdown waiting for it works

**problem reports and overlay:**

- Problem report shows the key facts as a QR code, recent crashes, and how long the last starts took
- if Android restarts itself without a reboot, the problem report includes the logs of that moment
- Settings > Performance overlay: a frame time graph, and an FPS log per game for testers (off by default)

**consoles:**

- R36 Ultra: built-in Wi-Fi works properly now, the deep sleep freeze and the no-sound-after-sleep bug are fixed, and the stick RGB app is finished
- MagicX XU10 and R36 Ultra X are no longer experimental. R36 Ultra X: rumble works, the speaker is no longer muted, charges to 4.2 V
- new experimental profiles: R45H, R36S V12 variant 1 Panel 3, R36S V12 variant 1 Panel 8 with the built-in speaker amplifier (for V12s whose speaker stayed silent), R36S with a replacement Panel 4 Type 1 screen, the KirbX clone, OkRoll (two variants), Soy Sauce Y3506 V05 batch 2551, Soy Sauce V05 with a 2-command panel, Soy Sauce Y3506 V06 batch 2604 (1.8 V panel, select it before the first boot) and an R36S Panel 2 repair folder. most of these are untested, tell me
- silent speaker on your clone? Kernel Tweaks has "Speaker amplifier" (built-in or external), and keeping speaker and headphones both on for clones without headphone detection
- there's a short black moment between the logo and the boot animation now. that's on purpose: the kernel starts the screen fresh, the safe way on every panel

**SD flasher:**

- the flasher can put any of seven game systems on the card: dArkOS, dArkOSRE, dArkOSen, dArkOS4Clone, and on request ArkOS4Clone, ArkOS and, experimentally, MustardOS
- new look on the desktop, one step at a time, with a console search
- catches fake cards before writing, checks your computer's free space, downloads resume when they break off, and errors say what happened and what to do next
- bootloader and kernel options, hotfix install from the hotfixes repo, and a text mode when the window can't open
- read the [flasher releases](https://github.com/andr36oid/andr36oid_sdflasher/releases) for the rest

**games tested this cycle** (tested does not mean the game plays flawlessly/full speed)

| console | games |
|---|---|
| 3DS | A Link Between Worlds, Ace Combat: Assault Horizon Legacy, Animal Crossing: New Leaf, Cave Story 3D, Dead or Alive: Dimensions, Donkey Kong Country Returns 3D, Fire Emblem Awakening, Kid Icarus: Uprising, Kirby Triple Deluxe, Mario Kart 7, Mario Party: Island Tour, New Super Mario Bros. 2, Ocarina of Time 3D, Paper Mario: Sticker Star, Pilotwings Resort, Pokémon X, Professor Layton and the Miracle Mask, Resident Evil: The Mercenaries 3D, Star Fox 64 3D, Super Mario 3D Land, Super Street Fighter IV: 3D Edition, Yoshi's New Island |
| Dreamcast | Crazy Taxi 2, Dead or Alive 2, Giga Wing 2, Legacy of Kain: Soul Reaver, Marvel vs. Capcom 2 |
| N64 | Banjo-Kazooie, Diddy Kong Racing, F-Zero X, GoldenEye 007, Mario Kart 64, Paper Mario, Perfect Dark, Star Fox 64, Super Mario 64, Super Smash Bros., The Legend of Zelda: Majora's Mask, The Legend of Zelda: Ocarina of Time |
| PS1 | Ape Escape, Bloody Roar II, Crash Team Racing, Final Fantasy Tactics, Medal of Honor, Spider-Man |
| PSP | God of War: Chains of Olympus, God of War: Ghost of Sparta, Grand Theft Auto: Vice City Stories |
| Saturn | Disasteroids, Flicky's Flock, Saturn Bomberman, Sexy Parodius, Street Fighter: The Movie, Suiko Enbu, Taroumaru, Virtua Skimmer |
| Game Boy Color | uCity |
| NES | Thwaite |

**known:**

- 3DS: most of these consoles have 1 GB of RAM and Android needs 350-400 MB of it. a whole 3DS has to fit into the rest, so bigger games can close without warning when it runs out. save often
- 3DS in RetroArch: rarely, a game closes with a GPU error (seen three times in testing). tell me the game
- 3DS: frame skip can leave an old picture behind for a moment. tell me the game
- Deadcast, Deadstation, PPSSPP 2.0 and Pocket Native are new. tell me which games misbehave
- PS1 starts with a digital pad. for games that need the sticks (Ape Escape), set the controller type to DualShock in RetroArch's controls for that game
- some clones can still freeze when waking from sleep. the console tests deep sleep once per kernel and turns it off if the console doesn't come back. if yours still restarts by itself after a freeze, save a problem report and send it to me
- 5.10 on a profile that isn't in the "tested on" line above is untested. if your console doesn't like it, tell me
