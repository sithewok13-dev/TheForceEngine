<!--
  The GitHub release text for a release run of .github/workflows/ios.yml: a
  manual run of branch ios with "release" set to a tag such as ios-v0.1
  (gh workflow run ios.yml --ref ios -f release=ios-v0.1). The run stops
  before building unless this file has a "### What's in <tag>" heading line
  for that tag, written exactly like that and on a line of its own. A '-' in
  the version after "ios-" (ios-v0.1-beta1) makes a prerelease; without one
  the release is marked as the latest release. Links must be absolute:
  relative links don't resolve on a release page. Keep each paragraph and
  list item on one line: a release page turns every line break into a
  visible one. The owner must see a preview (phone and desktop widths) and
  say "Publish ios-v0.1" before the release run.
-->

**Dark Forces for iOS v0.1**: an unofficial iPhone and iPad build of [The Force Engine](https://theforceengine.github.io/), the open-source rebuild of LucasArts' Jedi Engine, playing *Star Wars: Dark Forces* with on-screen touch controls made for it.

**You need your own copy of Dark Forces; no game files are included.** Either the *Dark Forces Remaster* (Steam: https://store.steampowered.com/app/2292260/ or GOG: https://www.gog.com/en/game/star_wars_dark_forces_remaster) or the original 1995 game (Steam: https://store.steampowered.com/app/32400/, GOG or CD). You copy its folder from your computer onto your iPhone (see *Install*).

**New here?** *Known limitations*, *Requirements* and *Install* are near the bottom of this page, just above the download.

### What's in ios-v0.1

The first numbered release. Everything here is new:

- **The whole of Dark Forces on your phone,** from the Agent menu to the Arc Hammer, with its music, sound and cutscenes. The Agent menu, the briefings and the game's menus work with a tap.
- **Both editions:** the *Dark Forces Remaster*'s files (Nightdive Studios, 2024) or the original game's. The app finds the folder by itself.
- **The Remaster's HD graphics:** sharper walls, enemies, weapons and HUD in true colour, on by default where the files and the device allow. **HD** in MENU's tray switches back to the original look and again.
- **Touch controls made for Dark Forces:** a move stick under your left thumb, drag to look, FIRE with ALT (secondary fire) beside it and CROUCH, USE and JUMP round it, and MAP for the automap.
- **Buttons for your items,** as pictures in the top row: the PDA, the headlamp, IR goggles, gas mask and ice cleats, each shown once you have it. The lamp, IR goggles and gas mask show the battery left in a ring while they're on.
- **A weapon wheel** on NEXT WPN that picks any weapon, with each weapon's own picture from your game and its ammo: fists, Bryar pistol, rifle, thermal detonators, repeater, Jeron fusion cutter, mortar, mines, concussion rifle and assault cannon.
- **Quick save and quick load** on a short hold of QUICK SAVE and QUICK LOAD.
- **60 or 120 frames a second** (120 on ProMotion iPhones and iPads).
- **Tilt aiming** (off unless you switch it on), the look speed, and see-through buttons (OPACITY).
- **CAMERA:** photos, bursts, group selfies with the enemies around you posing for the lens, Action Freeze (stop the action and fly the camera round it, Kyle included) and a cinematic burst. Photos go to your Photos app.
- **The cheat** (`sithewok`): god mode, every weapon and item, ammo kept full, fly and walk through walls, and one of Kyle's own lines as it comes on. **LEVEL** lists every mission: tap one to go there.
- **AUTOPLAY:** a self-playing show for screen recordings. Kyle takes on a group of enemies in a level by himself, played like a person would, until you double tap (a new fight) or hold (back to your game).
- **A build stamp** under MENU's tray (such as *build 31 · Nov 9*), so you can tell which build you have.

**This is the first release, so it has had little testing:** see *Known limitations*.

---

### How to play: every control explained

The touch controls appear while you're playing a mission, and hide in the menus, the Agent menu, briefings and cutscenes (there you just tap, as you'd click with a mouse; a tap skips a cutscene). The game runs in landscape, either way round.

Where everything is (on a phone, turn it sideways to see the whole picture):

```
 NEXT  MAP  PDA LAMP IR MASK CLEATS  CAMERA  CHEAT  QUICK  QUICK  MENU
 WPN                                                 SAVE   LOAD
  [LOOK][SENS][GYRO][RUN][OPACITY][FPS][HD][AUTOPLAY][camera][CHEAT][LEVEL][keyboard]
                     (MENU's tray, while it's open)

                                                          JUMP
                                                   USE
     ( o )  move stick: appears                         FIRE   ALT
            where your left thumb lands       CROUCH

  [ shields, health, lives ]                           [ ammo ]
```

Exact positions shift a little to fit your screen and the camera cutout. A touch just beside a button still counts.

#### Moving and looking

- **Move:** put your left thumb down anywhere on the left side: the stick appears under it. Push to walk and strafe; push right out to the ring's edge to run. With **RUN** on in MENU's tray (Always Run, off to start with), any push runs.
- **Look:** drag anywhere else with your right thumb to turn and look up and down. Dragging on FIRE, ALT, USE, JUMP or CROUCH also looks, so you can aim while you hold them.
- **LOOK** in MENU's tray sets how fast the drag turns (0.5x to 3x; a tap steps it, a hold puts it back to 1x).

#### Buttons

- **FIRE:** the weapon's main fire, as long as you hold it. **ALT:** the weapon's secondary fire, for the weapons that have one.
- **USE:** opens doors, presses switches and lifts. **JUMP** and **CROUCH:** as long as you hold them.
- **MAP:** Dark Forces' automap, on and off.
- **The items** sit in the top row after MAP, as pictures: **PDA** opens the game's PDA (objectives and map); **LAMP** switches the headlamp on or off (it needs battery), with a beam drawn while it's on; **IR** switches the night-vision goggles, whose lenses glow green while on; **MASK** (gas mask) shows cyan eyepieces and puffs of breath while on, and **CLEATS** (ice cleats) light-blue spikes. While LAMP, IR or the mask is on, a ring round it shows the battery left: green, then yellow, then red when it's nearly gone. The game's messages (such as "ICE CLEATS ON") show just under the top-left buttons, clear of the notch. PDA and LAMP are always there; IR, MASK and CLEATS appear once you've picked them up, with no gaps. On a small iPhone (SE size) the last two or three items move to a short row underneath.
- **NEXT WPN:** a tap changes to the next weapon; see the wheel below.
- **MENU:** a tap opens the game's menu (save, load, options, quit). Hold it for the tray (below).

#### The weapon wheel (NEXT WPN)

- Slide a finger from NEXT WPN (10 points is enough) and the wheel opens at once; or hold the button for a moment and it opens to tap.
- One slice per weapon, with its own picture from your game and its ammo. A weapon out of ammo is greyed; one you haven't found yet is dark.
- Lift on a slice to take that weapon; lift in the gap at the bottom to cancel. A small tick of the phone marks each slice.
- The game holds still while the wheel is open.

#### QUICK SAVE and QUICK LOAD: why the short hold

- Hold QUICK SAVE or QUICK LOAD for 0.3 seconds: a ring fills, and when it closes the game saves or loads its quick save.
- The short hold is there so a thumb that brushes the corner while fighting can't load an old game by mistake. Slide off the button to cancel. If both are held, QUICK SAVE wins.
- For named saves, use the game's own menu (MENU, tap).

#### MENU and its hidden tray

Hold MENU for half a second: a row of small buttons opens under it. Each remembers its setting.

- **LOOK:** how fast a drag turns (see above).
- **SENS** and **GYRO:** tilt aiming (below).
- **RUN:** Always Run. Off, the stick walks and runs only near its edge; on, any push runs.
- **OPACITY:** a slider under the tray for how solid the buttons look (20% to 100%); hold it for 100% again.
- **FPS:** a tap shows or hides a frame rate readout. Hold it to switch between 60 and 120 frames a second.
- **HD:** the Remaster's HD graphics on or off (only with the Remaster's files).
- **AUTOPLAY:** the self-playing show (below).
- **The camera symbol:** shows or hides CAMERA; hold it for CAMERA's options.
- **CHEAT:** shows the CHEAT button and switches the cheat on (below); tapped again, it leaves cheat mode.
- **LEVEL:** while the cheat is on, the list of missions.
- **The keyboard:** brings up the iPhone's keyboard, to type the game's own cheat codes.
- Under the tray, in small dim letters, the build stamp.

#### Tilt aiming (gyro)

- **GYRO** steps through OFF (the default), TOUCH (tilting aims while either thumb is down; lifting both holds the view still) and ALWAYS.
- **SENS** sets how strongly a tilt turns: 1.0, 1.5 (the default), 2.0 or 3.0.

#### The camera: photos, selfies, bursts and Action Freeze

- **Tap CAMERA:** a photo. **Slide it sideways:** a burst of photos.
- **Hold it half a second:** a group selfie. The enemies nearest you come close and pose together, all facing the lens, in a new arrangement each time (a huddle, faces peeking in, rows, a tiny one far off, a totem on shoulders...). Everyone else and every shot in the air is hidden for the photo. If nobody is about, it says *No one around for a group photo*.
- **Slide it down:** Action Freeze. The game stops and you fly the camera round the scene, Kyle included; the shutter takes photos; X goes back.
- **Slide it up:** a cinematic burst, five photos from changing angles.
- Photos go to your Photos app (it asks once for permission to add photos); without permission, they go to the `Screenshots` folder in the app's folder in Files.
- Hold the camera symbol in MENU's tray for the options: which kind of photo (the clean view, with the HUD, or with the HUD and the buttons), how many selfies a hold takes (1, 3 or 5), and Action Freeze on or off.
- A selfie, burst or freeze changes nothing in your game: everything is put back exactly as it was.

#### The cheat (sithewok)

- Tap **CHEAT** in MENU's tray: the CHEAT button appears (a thermal detonator) and the cheat comes on, with one of Kyle's lines. Typing `sithewok` on the keyboard does the same.
- Hold the CHEAT button half a second to switch the cheat off (grey) or on again (lit). A tap does nothing, so it can't be hit by accident.
- While it's on: you can't be hurt, you get every weapon and item, and your ammo stays full. Hold **JUMP** still for half a second to fly (small red FLY under it); hold **USE** still for half a second to walk through walls (NOCLIP).
- **LEVEL** in MENU's tray (while the cheat is on) lists the game's missions: tap one to go straight there.
- The cheat is always off when you start the app; the CHEAT button stays where you left it.

#### AUTOPLAY

- Tap **AUTOPLAY** in MENU's tray for its panel: which levels (shuffle all, or pick one), the difficulty, how big the crowd is, whether the alarm wakes everyone, the weapons, whether the HUD and the controls show. Then START.
- Your game is saved first ("Before AUTOPLAY"). Kyle is put near a group of enemies in a level and fights them by himself, with god mode and full ammo, like a person playing. More come in as they fall.
- **Double tap:** a new fight (another level, or another group in the level you picked). **Hold** half a second: AUTOPLAY ends and your saved game comes back.

#### Menus, leaving the app, and the files

- In the menus, tap as you'd click. Drag to scroll The Force Engine's settings windows.
- The app's own files (settings, saves, screenshots and the log, `the_force_engine_log.txt`) are in the `TheForceEngine` folder in *Files > On My iPhone > Dark Forces*.

### Known limitations

- **Sorry about the bugs.** This is an unofficial beta, made without a Mac: expect bugs, and keep a copy of your saves.
- **Multiplayer:** Dark Forces has no multiplayer, so neither does this app.
- **Tested on an iPhone with the Remaster's files.** Not tested by us: iPad, the original game's files on their own, game controllers and keyboards, iPhones without ProMotion. The pictures on the project page come from the same game code on a computer.
- The Remaster's remastered video cutscenes don't play; the original cutscenes do.
- HD needs the Remaster's files and a device whose graphics can do it; otherwise the app keeps the original look.
- The Force Engine's own level editor and system MIDI are left out of the app.

### Requirements

- An iPhone or iPad with **iOS 18** or newer. Tried on an iPhone only; iPads have not been tried.
- Your own **Dark Forces**: the *Dark Forces Remaster* (Steam or GOG) or the original game (Steam, GOG or CD). It needs the folder with `DARK.GOB` in it.
- A way to sideload an `.ipa`: SideStore (https://sidestore.io), AltStore Classic (https://altstore.io), Sideloadly (https://sideloadly.io) or Feather. With a free Apple ID, apps stay signed for 7 days (SideStore and AltStore can refresh them for you), and only 3 sideloaded apps can be active at once.

### Install

1. **Get the app.** Easiest: on your iPhone, open https://sithewok13-dev.github.io/dark-forces/ and tap *Add to SideStore* or *Add to AltStore*, then install **Dark Forces** from that source. Or download `DarkForces-iOS-unsigned.ipa` (under *Assets* below) and sign it with your sideloading tool. The source address, for adding by hand: https://raw.githubusercontent.com/sithewok13-dev/TheForceEngine/ios/packaging/ios/altstore-source.json
2. **Open the app once.** It shows *Game files needed*: that's expected. It has just made its folder in the Files app: *On My iPhone > Dark Forces* (*On My iPad* on an iPad).
3. **Copy your game folder into that folder.** From a computer, Finder (Mac) or iTunes (Windows) can copy it in too, under the app's files.
4. **Dark Forces Remaster:** copy its whole folder, for example `STAR WARS Dark Forces Remaster` (on Steam: right-click the game, *Manage > Browse local files*). The large `movies` folder inside it can be left out (those videos don't play yet).
5. **Original Dark Forces:** copy the folder that has `DARK.GOB` in it, with its `LFD` folder (on Steam that is `dark forces/Game`; on GOG, the game's folder).
6. The folder can keep its own name, and upper or lower case doesn't matter. The app looks for `DARK.GOB`, also one folder further down, and **starts the game by itself** as soon as it finds it (or tap **Check Again**).
7. **Updating:** install the new version over the old one with the same tool and Apple ID, and your game files and saves stay.
8. **Saves** are in the `TheForceEngine` folder next to your game folder. Copy that folder somewhere safe before you delete or reinstall the app: deleting the app deletes its files.

Found a bug? Please report it here, not to the upstream The Force Engine project, and say you're on **ios-v0.1** (the app shows its build number under MENU's tray): https://github.com/sithewok13-dev/TheForceEngine/issues

**Download:** `DarkForces-iOS-unsigned.ipa`, under *Assets* below. The *iOS latest build* prerelease, also on the Releases page, is rebuilt automatically after every code change, before anyone has tried it: use this release.

---

**Thank you** to the people whose work this stands on. The Force Engine is by **Lucius (luciusDXL)**, who reverse-engineered LucasArts' Jedi Engine and rebuilt Dark Forces with remarkable care (https://github.com/luciusDXL/TheForceEngine), with **Jerethk**, **Karjala** and every contributor and tester in its credits: Manuel Lauss, Matthew Gilmore, RC2225, Kevin Foley, Craig Yates, Pawel "Dzierzan" Dzierzanowski, Secbase Unlimited, Eliotttate, acpushbutton, Azamat H. Hackimov and many more (https://github.com/sithewok13-dev/TheForceEngine/blob/ios/TheForceEngine/Documentation/markdown/Credits.md). Thanks also to **LucasArts**, who made Dark Forces in 1995, and **Nightdive Studios**, whose Remaster brought it back with HD graphics.

Unofficial build, not affiliated with or endorsed by Lucasfilm, Disney, LucasArts, Nightdive Studios or The Force Engine project. Star Wars and Dark Forces are trademarks of their owners. No game files are included.

The Force Engine is free software under the GNU GPL v2 (https://github.com/sithewok13-dev/TheForceEngine/blob/ios/LICENSE). The source code, iOS changes included, is the `ios` branch: https://github.com/sithewok13-dev/TheForceEngine/tree/ios (this release is the tag `ios-v0.1`: https://github.com/sithewok13-dev/TheForceEngine/tree/ios-v0.1).

The app also includes libraries under their own licences: SDL2 (zlib licence, https://github.com/libsdl-org/SDL/blob/release-2.32.10/LICENSE.txt), SDL2_image (zlib licence, https://github.com/libsdl-org/SDL_image/blob/release-2.8.12/LICENSE.txt), ANGLE (BSD licence, https://chromium.googlesource.com/angle/angle/+/refs/heads/main/LICENSE), and the libraries built into The Force Engine (Dear ImGui, GLAD, TinySoundFont, Nuked-OPL3, AngelScript and others), each listed with its licence in The Force Engine's credits (link above).
