# Dark Forces for iOS (The Force Engine): notes for Claude Code sessions

An unofficial iPhone/iPad build of The Force Engine (TFE) playing Dark Forces,
app name **Dark Forces**, bundle id `com.sithewok.darkforces`. The owner plays
it on an iPhone (iOS 18+), isn't a programmer, and reads everything on a phone.
They own both the original Dark Forces and Nightdive's Dark Forces Remaster
(Steam/GOG); the Remaster's files are the test priority.

- **Build branch:** `ios`. `master` is left as upstream (luciusDXL/TheForceEngine).
- **Stage 1 (done):** the app starts, finds the player's files, plays in TFE's
  software renderer at full screen with sound and music, menus by touch (SDL's
  touch-as-mouse, drag-to-scroll in ImGui windows). **Stage 2 (in progress):**
  touch game controls, following the standard below. The finger is the
  game's mouse in its menus (main.cpp, display pixels; the Agent menu and
  briefing map it onto their 4:3 screen), a tap skips cutscenes, the game
  starts at the Agent menu (no intro), the agent name box brings up the
  keyboard. While a mission is played, the controls are the Serious Sam
  port's overlay, copied: `ios/IOSTouch.m` / `.h` (C core + UIKit view), with
  Dark Forces' buttons (ALT in ZOOM's place; no PREV WPN; along the top-left
  row NEXT WPN, MAP, then smaller item buttons PDA, LAMP, IR, MASK, CLEATS,
  each shown once the player has the item (the PDA and headlamp always),
  packed with no gaps, a tap pressing the game's own key for it, lit while
  the game has it on; hidden in AUTOPLAY. They have no ring or back,
  only a drawing (Core Graphics, from the owner's chosen mockup: 82% white
  strokes, a soft dark shadow): PDA a handheld with a green screen, LAMP a
  lamp with its band, IR goggles, MASK a face with eyepieces and a filter,
  CLEATS a boot with spikes. On: LAMP a warm beam, yellow lens and glow; IR
  green lenses with a halo; MASK cyan eyepieces, breath puffs, cyan glow;
  CLEATS a faint blue boot, light-blue spikes, a soft glow (PDA has no on).
  LAMP, IR and MASK, while on, show the shared battery
  (`IOSTouchHud.fBattery`) in a ring from the top, clockwise: green above
  50%, yellow 20-50%, red below. Those that
  would leave CAMERA and CHEAT no room in the row go to a short row under it,
  from the left: MASK and CLEATS on an SE, from IR on with Display Zoom) and weapon wheel;
  the game's message line ("ICE CLEATS ON") is moved under the top-left
  row (or the items' short row), its left at NEXT WPN's, and scaled down
  only if it would pass the right safe edge (`IOSTouch_GetMessagePlace` ->
  `iosGame_messagePlace` -> `displayHudMessageIOS` in `hud.cpp`, both the
  software and GPU HUDs); the rest of the HUD stays where it was;
  `TFE_DarkForces/iosGame.cpp` is the game side (mode, weapons, holding the
  game still, actions after the input mapping, look and tilt aiming into the
  mouse motion, HUD offsets from the overlay's HUD frame, the sithewok cheat
  on TFE's own cheats: god mode, LAMAXOUT, ammo kept full, fly, noclip,
  level warps; Kyle's lines). CAMERA: `ios/IOSCapture.c`, `IOSPhotos.m`,
  `IOSSelfieShots.c` (from Sam) with grabs of the 8-bit frame
  (`IOS_ReadFrameRGBA`); selfies, Action Freeze and the cinematic burst are
  `TFE_DarkForces/iosCamera.cpp` (a photo view drawn from its own camera
  through `iosCamera_drawWorld` in `mission.cpp`, no weapon or HUD; poses,
  hiding and moves applied only while that view is drawn and put back right
  after, every frame). A selfie (the long press) is a group photo from
  the player's phone, with no player in it: the nearest enemies are
  brought in close and pose together, all facing the lens in their
  standing frame (now and then a step of their walk; never an attack,
  pain or death frame), an arrangement per photo (huddle, faces peeking
  in at the frame's edge, rows, a corner, a tiny one far off between two
  faces, a totem or pyramid on shoulders, one held up high), anyone
  whose face would be hidden stood up on something; everyone else in
  view, and every shot and blast, is hidden; nobody about gives "No one
  around for a group photo". Action Freeze and the cinematic burst draw the player as
  HUMAN3.3DO coloured as Kyle.
  AUTOPLAY (MENU's tray: its panel in `IOSTouch.m`, seven remembered rows,
  a weapon picker with the wheel's pictures, START, the hint "Double tap:
  new fight · Hold: exit"; LEVELS' PICK ONE reuses the cheat's list of
  levels) is a self-playing show for screen recordings:
  `TFE_DarkForces/iosAutoplay.cpp`. START saves the game ("Before
  AUTOPLAY", `autoplay.tfe`; if that fails it doesn't start, with a message
  on the overlay's line), loads a level (shuffled, or the one picked)
  straight in at its own difficulty (no briefing, cutscene or agent progress
  saved: hooks in `darkForcesMain.cpp` and `mission.cpp`) and plays a fight:
  one of the level's top few groups (by size and light) at random, Kyle
  placed somewhere safe near it with a clear view of them
  (`player_iosPlace`), copies of its own kinds added (CROWD; at most 36
  enemies about; kinds noted in `obj_setEnemyLogic`), everyone near woken
  (ALARM). Once the group is down, or no one is in sight for a while, more
  of its kinds come in from out of sight; with nothing to copy he goes
  after the nearest left; lost or stuck, he's put back near the group. The
  autopilot plays like a person, through the input mapping and mouse
  motion as the overlay does (the view on a spring with a reaction delay,
  a wandering aim that settles before firing, varied footwork on an eased
  stick, bursts with a tail, glances, weapon changes in lulls), with god
  mode and full ammo. It runs until the player acts, with no timer and
  nothing on screen: a double tap (`IOSTOUCH_REQ_AUTOPLAYNEXT`) is a new
  fight (SHUFFLE ALL: another level, never the current one; PICK ONE:
  another group in the level; ignored while a level loads; a light
  haptic), a long press of 0.5 s held still (not one landing at a screen
  edge, nor a touch iOS cancels) ends it and loads the save back (a success
  haptic), a single tap does nothing. The overlay keeps the show's mode
  (`IOSTOUCH_AUTOPLAY`) through its loads, so no touch reaches the game;
  it shows nothing, or with CONTROLS ON the controls as in play, worked as
  a player's thumbs would from what the autopilot does
  (`IOSTouch_SetAutoplayDisplay`: the stick under a left thumb, FIRE, ALT,
  JUMP, CROUCH and NEXT WPN lit as used; no right thumb is drawn, the
  owner's call; display only).
- **iOS code:**
  - `ios/`: the app around the engine. `ios_app.cmake` (bundle, Info.plist,
    icon, support files, ANGLE frameworks), `Info.plist.in`, `Assets.xcassets`,
    `IOSGameData.m` (first-launch screen, finding the game folder),
    `iosAngle.cpp/.h` (OpenGL ES 3.0 context from ANGLE on SDL's Metal view; the
    `SDL_GL_*` calls in the render backend become these), `iosApp.h`,
    `build-deps.sh` (SDL2 + SDL2_image for iOS), `toolchain.cmake`.
  - Game-pool bitmaps (the wheel's fists icon, CAMERA's figure) are allocated
    in the game's memory even when loaded mid-mission (`rtexture.cpp`): in the
    level's they went stale at the next level change and the GPU renderer's
    packing crashed on them.
  - Any wait on the main thread must run the main run loop
    (`CFRunLoopRunInMode`), never sleep: asleep, UIKit holds touches back for
    seconds. TFE's frame limiter waits through `TFE_System::sleep`, which on
    iOS does that (`system.cpp`).
  - Engine changes are `#ifdef TFE_IOS` (app, paths, defaults, touch menus) or
    `#ifdef TFE_GLES` (OpenGL ES 3.0 path in `TFE_RenderBackend/Win32OpenGL`:
    shims at the end of `gl.h`, glad loads all entry points, shader header in
    `shader.cpp`, caps in `openGL_Caps.cpp`; ImGui's ES3 backend via `imconfig.h`).
  - Paths on iOS: game files anywhere in Documents (the folder with DARK.GOB, up
    to two levels down); settings, saves, screenshots and the log in
    `Documents/TheForceEngine/`; temp files in Application Support.
  - The GPU renderer (and with it true color and the Remaster's HD textures,
    sprites and HUD) runs on ES 3.0: its texture buffers are 2D textures there
    (`shaderBuffer.cpp`, read by `tfeBufferFetch()` from `shader.cpp`'s GLES
    header), its clip distances come from GL_ANGLE_clip_cull_distance (ANGLE on
    Metal) or GL_EXT_clip_cull_distance (Mesa), and `noperspective` is emulated
    (`TFE_GLES` in the model shader). Without the clip extension it falls back to
    the software renderer, which stays the iOS default. HD (OGV) cutscenes,
    system MIDI and the editor are off.
- **CI:** `.github/workflows/ios.yml` (macOS): ANGLE built once and cached
  (`ANGLE_REV`, same revision as the DOOM 3 and Jedi Knight ports), deps cached,
  artifacts `DarkForces-iOS-unsigned.ipa` and `build-log`, and the .ipa on the
  `ios-latest` release, marked Latest and put at the top of the
  AltStore/SideStore source (every build goes to everyone, the owner's
  call, Dec 2026); fails if game data is in the app. Upstream's
  `ubuntu-gcc.yml` only runs on `master`. Numbered releases: a manual run on
  `ios` with `release=ios-vX.Y` (as Sam's: the notes need the exact line
  `### What's in <tag>`, the tag is made at the built commit, only
  `RELEASE_IPAS`), then the AltStore/SideStore source
  (`packaging/ios/altstore-source.json`, `update_altstore_source.py`) gets
  the release, committed to `ios` ([skip ci]; `docs/**` and `packaging/**`
  are in paths-ignore).
- **Docs:** `docs/ios/README.md` (install and where the game files go),
  `docs/ios/RELEASE_NOTES.md` (the release text and full guide, HOUSE_STYLE
  4.3), `docs/ios/screenshots/` (from a desktop build with the Remaster's
  files, HD on; used by README.md's top section and the source).

## Testing without a Mac

- Desktop build: `cmake -S . -B /tmp/tfe-linux -G Ninja` (from the build dir:
  upstream's CMake symlinks the support folders into the current directory).
- GLES test build (the iOS GL path on Linux, Mesa under Xvfb):
  `-DCMAKE_CXX_FLAGS=-DTFE_GLES=1 -DCMAKE_C_FLAGS=-DTFE_GLES=1
  -DCMAKE_CXX_STANDARD_LIBRARIES=-lGLESv2`, run with `TFE_DATA_HOME=<dir>` and
  `xvfb-run -s "-screen 0 852x393x24"` (an iPhone's screen in points).
- Shaders: check the software path's (blit, overlay, bloom) as GLSL ES 3.00 with
  `glslangValidator`, with the same `#version 300 es` + precision header.
- Objective-C and the ANGLE file only compile in CI. No game data is available
  in the cloud: gameplay is only tested by the owner on the device.

## Rules

- **Game data:** never commit, upload, bundle or publish game files (GOB, LFD,
  LAB, the Remaster's KPF, videos, installers, zips), here or anywhere public.
  Work on local copies only.
- **Commits:**
  - Identity `Claude <noreply@anthropic.com>` (already configured); never the
    owner's email or name. Subject `iOS: ...`, then a plain wrapped body.
  - End with the attribution trailer lines your session provides. Apart from
    those, no AI model names in commits, code or docs.
  - No PRs unless asked. Never stash, reset or check out over a working tree that
    another job may be editing. Push with `git push -u origin ios`.
- **Releases:** each push to `ios` updates the public `ios-latest` release,
  the repository's Latest release and the top of the AltStore/SideStore
  source: every build goes to everyone (the owner's call, Dec 2026).
  Numbered releases are optional (one is Latest until the next push). Before
  a numbered release or other public text (README, website wording, release
  notes), build a preview and wait for the owner's explicit go.
- **Touch controls standard** (shared with the owner's other ports; keep it the
  same in stage 2):
  - Move stick where the left thumb lands; drag elsewhere to look.
  - QUICK SAVE / QUICK LOAD: a 0.3 s hold with a ring. Sliding off cancels;
    QUICK SAVE wins a tie.
  - Stick: past its dead zone (0.15 of the radius) a creep, faster up to a
    full walk at 0.6, running from 0.85 (the run key). ALWAYS RUN (tray): any
    push runs.
  - MENU: tap = game menu; hold 0.45 s = tray with SENS, GYRO, RUN (ALWAYS
    RUN: two chevrons, lit when on, OFF by default, remembered), OPACITY, FPS,
    keyboard. OPACITY: tap = a slider under the tray (20-100%, 5% steps) for
    every control but the tray; held 0.45 s = back to 100%. Remembered.
    Under the open tray, centred, the build stamp in small dim text, not a
    button ("build 80 · Nov 9": SWBuildNumber, CI's run number, and
    SWBuildDate, UTC, from Info.plist; "build dev" without them). Each push
    to ios publishes the public `ios-latest` release (Latest), whose text starts
    "Build 80 · 2026-11-09" (the owner's builds page reads it).
  - FPS (tray): tap = show/hide the FPS readout; held 0.45 s (ring) = 60 <->
    120 ("FPS\n60", default 60) with a toast and a haptic. Remembered. A
    display link asks the screen for it and TFE's own frame limit follows it
    (`iosGame_frameRate`, which also logs fps and ms per frame every 5 s of
    play). Dark Forces runs on real time (145 ticks/s, fractional ticks), so
    120 is safe.
  - GYRO: OFF (default) / TOUCH (aims while either thumb is down; lifting both
    freezes the view) / ALWAYS. SENS 1.0/1.5/2.0/3.0, default 1.5. Remembered.
  - NEXT WPN: tap = next; a 10 pt slide opens the weapon wheel at once; a 0.3 s
    hold opens it to tap. The gap at the bottom cancels. The game holds still
    while a wheel is open. A haptic tick per slice.
  - HUD and buttons stay clear of the corners, the notch or Dynamic Island, and
    the home bar.
- **Testing:** say plainly what was and wasn't tested. The owner tests on the
  device.
- **Lean mode:** small contexts, no full log or file dumps (grep/sed/head/tail),
  reuse builds.
- **Talking to the owner:** plain words, short messages, direct links, and
  honesty about mistakes and untested things. If they skip a question, choose a
  sensible default and say what you chose.
