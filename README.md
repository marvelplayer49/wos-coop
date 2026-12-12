# WoS Co-op: split-screen co-op for Spider-Man: Web of Shadows (PC)

A fan-made mod that adds **local split-screen co-op** to the PC version of *Spider-Man: Web of Shadows*. A second
player joins you in the open city on a second controller, with their own half of the screen and their own camera.

- **Two players in the open city**, each with their own camera. Streets load around both players, even when they're
  far apart.
- **Player 2 can switch characters**: Spider-Man, **Iron Man**, **Wolverine**, **Black Cat**, **Luke Cage** and
  **Moon Knight**. The four heroes have their own combos, ranged moves, dodges and wall climbing.
- **Iron Man for either player**, with the controls from his own game: hover, flight, afterburner, repulsors,
  unibeam, missiles, grabs, takedowns, and 8 suits to switch between. His model and moves are converted from **your
  own copy** of *Iron Man* (2008, Xbox 360). See [Getting Iron Man](#getting-iron-man).
- One installer that puts everything in place and uninstalls cleanly.

> **Beta.** This is a work in progress, tested mainly on one PC. Things may break. If they do, see
> [If something goes wrong](#if-something-goes-wrong).

---

## Download

Get **`WoS-Co-op-0.9.8-Setup.exe`** from the [Releases](../../releases) page.

The installer isn't code-signed, so Windows SmartScreen may say it "protected your PC". Click **More info**, then
**Run anyway**.

## What you need

- **Spider-Man: Web of Shadows for PC, version 1.0.** The 1.1 patch isn't supported. When the game starts, the mod
  checks the game's exe and turns itself off if it doesn't recognize it. Setup tells you before installing if yours
  looks different.
- **Windows 10 or 11.**
- **Two controllers.** Player 2's controller must be an Xbox-type (XInput) controller. A PlayStation controller works
  through DS4Windows or Steam Input. Player 1 can use controller 1, or keyboard and mouse.
- *(Optional, for Iron Man)* your own **Iron Man (2008) for the Xbox 360** disc, as an `.iso` file or an extracted
  folder.

## Installing

1. Close the game if it's running.
2. Run **`WoS-Co-op-0.9.8-Setup.exe`**.
3. **Game folder.** Setup usually finds the game by itself. If it doesn't, click **Browse...** and choose the folder
   with `Spider-Man Web of Shadows.exe` in it, usually
   `C:\Program Files (x86)\Activision\Spider-Man - Web of Shadows\image\pc`.
4. **Iron Man (optional).** See [Getting Iron Man](#getting-iron-man). Leave the field empty to install without him.
5. Click **Install**. Windows asks once for administrator rights, because the game folder is in Program Files.
6. Start the game the way you always do.

What Setup changes:

- **The game folder:** adds `dinput8.dll`, a small loader that starts the mod. If another mod already had a
  `dinput8.dll` there, it's kept as `dinput8_chain.dll` and still loads.
- **`Documents\WoS Co-op\`:**
  - `bin\` holds the mod, its settings (`wos_coop.ini`) and a copy of Setup for uninstalling.
  - `ironman\` holds Iron Man's files, if you gave Setup your disc.
  - It also holds a read-me and the mod's log.
- **Windows' list of installed apps:** a "WoS Co-op" entry.

Installing a newer version later keeps your `wos_coop.ini`. The new defaults go next to it as
`wos_coop_default.ini`.

## Getting Iron Man

**This download contains nothing from the Iron Man game.** Setup builds his files on your PC from your own copy
of *Iron Man* (2008) for the **Xbox 360**. Only the Xbox 360 version's files work.

1. **Get your disc's files onto your PC**, in either form:
   - a disc image (`.iso`) of your Iron Man disc, or
   - the disc's files extracted to a folder, for example with
     [extract-xiso](https://github.com/XboxDev/extract-xiso). The folder has files like `IronMan.pkg`,
     `IronMan_Classic.pkg` and `IronMan_HulkBuster.pkg` in it.
2. **In Setup's Iron Man field**, click **Browse...** and choose either the `.iso`, or `IronMan.pkg` inside the
   extracted folder. The line under the field should say *"Found Iron Man's game files (8 of his 8 suits)"*.
3. **Click Install.** Setup converts his model, his 8 suits and his animations into `Documents\WoS Co-op\ironman`.
   That's about 100 MB and takes a few seconds.

Already installed the mod without him? Run Setup again, fill in only the Iron Man field, and click **Install**. It
won't ask for administrator rights again.

His 8 suits are Mark III, Mark II, Mark I (the escape suit), Tin Can, Classic, Extremis, Silver Centurion and
Hulkbuster. The Mark I suit can't hover or fly, as in his game.

## Playing co-op

1. Load your save and get into **the open city**.
2. Press **F7** on the keyboard. Player 2 appears next to player 1 and the screen splits: player 1 on top, player 2
   below. Controller 1 is player 1, controller 2 is player 2.
3. **F3** turns the split screen off and on. **F7** again brings player 2 back next to player 1.

## Controls

### Keyboard, for both players

| Key | What it does |
|---|---|
| **F7** | Player 2 joins. Press again to bring player 2 back to player 1. |
| **F3** | Split screen off / on |
| **/** | Player 1 switches between Spider-Man and Iron Man |

The other F-keys (F2, F6, F8 to F11) are experimental or developer tools. Leave them alone.

### Player 1

- **As Spider-Man:** the game's own controls, unchanged, on controller 1 or keyboard and mouse.
- **As Iron Man:** press **/** to switch. Press **/** again to go back to Spider-Man.

### Player 2 (controller 2)

| Button | What it does |
|---|---|
| Right stick | Player 2's own camera |
| **Back / Share**, tap | Next character: Spider-Man → Iron Man → Wolverine → Black Cat → Luke Cage → Moon Knight → Spider-Man |
| **Back / Share**, hold 1 second | Player 2 comes to player 1 |

Characters whose files are missing are skipped. Iron Man is skipped if you haven't converted his files, or if
player 1 is Iron Man already, because there's one Iron Man at a time.

- **As Spider-Man:** the game's normal controller controls.
- **As Iron Man:** the same controller buttons as player 1's Iron Man (below), on controller 2.
- **As Wolverine, Black Cat, Luke Cage or Moon Knight:**

| Xbox | PlayStation | What it does |
|---|---|---|
| Left stick | Left stick | Move |
| **X** | **Square** | Attack combo (keep pressing) |
| **A** | **Cross** | Jump |
| **Y** | **Triangle** | Ranged move |
| **B** | **Circle** | Dodge (where the stick points) |
| **LB** | **L1** | Climb walls (Wolverine and Black Cat) |

### Iron Man (either player)

These are the controls from his own game. Player 1 can also use the keyboard keys. Player 2 uses controller 2.

| Action | Xbox | PlayStation | Keyboard / mouse (player 1) |
|---|---|---|---|
| Move | Left stick | Left stick | the game's movement keys |
| Camera | Right stick | Right stick | mouse |
| Hover at the current height | **LT** halfway | **L2** halfway | **Shift** |
| Go up | **LT** all the way | **L2** all the way | **R** |
| Drop | let go of LT | let go of L2 | let go |
| Fly (where the stick points; look up or down to climb or dive) | **LB** held | **L1** held | **Ctrl** held |
| Dodge | **A** | **Cross** | **X** |
| Afterburner (in flight) / ground boost (on the ground) | **A** held | **Cross** held | **X** held |
| Punch combo (the 4th hit fires blasts from both palms) | **B** | **Circle** | left mouse |
| Grab: he flies up with the enemy and hurls them down | **B** held | **Circle** held | left mouse held |
| Takedown on an enemy in reach, else blast the car in front away | **X** | **Square** | **C** |
| Repulsors | **RT** | **R2** | **G** |
| Unibeam (hold to charge, let go to fire) | **RB** | **R1** | **V** |
| Missiles | **Y** | **Triangle** | **T** |
| Next / previous suit | **D-pad up / down** | **D-pad up / down** | **Page Up / Page Down** |

## Settings

Open `Documents\WoS Co-op\bin\wos_coop.ini` with Notepad. Each setting is explained above it. Some examples:

- `[split] Layout=1` puts the players side by side instead of top and bottom.
- `[p2] Characters=` sets which characters player 2's Share button goes through, and in what order.
- `[ironman] Suit=` sets the suit Iron Man starts in (`IronMan`, `IronMan_Extremis`, `IronMan_HulkBuster`, ...).

## If something goes wrong

The mod writes what it does to **`Documents\WoS Co-op\wos_coop_log.txt`**. The run before is
`wos_coop_log_prev.txt`. When you report a problem, attach that file and say what happened.

- **F7 does nothing.** Make sure you're in the open city, not in a menu or a cutscene. Check that Setup said your
  game is version 1.0. The log's first lines say whether the mod recognized your game.
- **Controller 2 doesn't work.** It has to be an XInput controller. For a PlayStation controller, use DS4Windows or
  Steam Input.
- **Iron Man doesn't appear.** Run Setup again with your Iron Man disc in the Iron Man field.
- **The game stops for a moment.** If you use the Treyarch Mod Manager's WOSTK, its menu and phone pause the game
  while they're open.

## Uninstalling

Use **Windows Settings > Apps > Installed apps > WoS Co-op > Uninstall**, or run Setup again and click
**Uninstall**.

- The loader leaves the game folder. If another mod's `dinput8.dll` was there, it's put back.
- Iron Man's files that Setup made are removed.
- Setup asks whether to keep your settings. Your logs stay.

## Not included

- **Venom** made from *Ultimate Spider-Man*'s model needs files converted from that game, so it's off.
- **Per-player suit models** need other suit mods' files, so they're off.
- **Iron Man's HUD picture** isn't made by Setup. While you play Iron Man, the HUD keeps Spider-Man's picture.

## Disclaimer

WoS Co-op is an unofficial fan project. It isn't affiliated with or endorsed by Activision, Marvel, Treyarch, Shaba
Games or SEGA. It contains no files from *Spider-Man: Web of Shadows* or *Iron Man*. You need your own copies of the
games. Thanks to the HavokLib project, whose notes on Havok's animation compression helped with reading Iron Man's
animations.
