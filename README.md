# WoS Co-op: split-screen co-op for Spider-Man: Web of Shadows (PC)

A fan-made mod that adds **local split-screen co-op** to the PC version of *Spider-Man: Web of Shadows*. A second
player joins you in the open city on a second controller, with their own half of the screen and their own camera.

- **Two players in the open city**, each with their own camera. Streets load around both players, even when they're
  far apart.
- **Player 2 can switch characters**: Spider-Man, **Iron Man**, **Daredevil**, **Captain America**, **Wolverine**,
  **Black Cat**, **Luke Cage** and **Moon Knight**. The last four have their own combos, ranged moves, dodges and
  wall climbing.
- **Player 1 has a character menu**: hold Back / Share to pick Spider-Man, Iron Man, Daredevil or Captain America.
- **Player 2's Spider-Man is Miles Morales**, so you can tell the two players apart. His model comes from a
  separate mod that you download yourself. See [Getting Miles Morales](#getting-miles-morales-for-player-2).
- **Iron Man for either player**, with the controls from his own game: hover, flight, afterburner, repulsors,
  unibeam, missiles, grabs, takedowns, and 8 suits to switch between. His model and moves are converted from **your
  own copy** of *Iron Man* (2008, Xbox 360). See [Getting Iron Man](#getting-iron-man).
- **Daredevil and Captain America for either player**, with their own combos, dodges, blocks, air slams and four
  powers each. Daredevil swings on his billy club's cable. Their models and moves are converted from **your own copy**
  of *Marvel: Ultimate Alliance 2* (Xbox 360). See
  [Getting Daredevil and Captain America](#getting-daredevil-and-captain-america).
- One installer that puts everything in place and uninstalls cleanly.

> **Beta.** This is a work in progress, tested mainly on one PC. Things may break. If they do, see
> [If something goes wrong](#if-something-goes-wrong).

---

## Download

Get **`WoS-Co-op-0.11.1-Setup.exe`** from the [Releases](../../releases) page.

The installer isn't code-signed, so Windows SmartScreen may say it "protected your PC". Click **More info**, then
**Run anyway**.

## What you need

- **Spider-Man: Web of Shadows for PC, version 1.0.** The 1.1 patch isn't supported. When the game starts, the mod
  checks the game's exe and turns itself off if it doesn't recognize it. Setup tells you before installing if yours
  looks different.
- **Windows 10 or 11.**
- **Two controllers.** Player 2's controller must be an Xbox-type (XInput) controller. A PlayStation controller works
  through DS4Windows or Steam Input. Player 1 can use controller 1, or keyboard and mouse.
- *(Optional, for Miles Morales)* the **"Beenox's Miles Morales"** mod's `.zip` from Nexus Mods.
- *(Optional, for Iron Man)* your own **Iron Man (2008) for the Xbox 360** disc, as an `.iso` file or an extracted
  folder.
- *(Optional, for Daredevil and Captain America)* your own **Marvel: Ultimate Alliance 2 for the Xbox 360** disc, as an
  `.iso` file or an extracted folder.

## Installing

1. Close the game if it's running.
2. Run **`WoS-Co-op-0.11.1-Setup.exe`**.
3. **Game folder.** Setup usually finds the game by itself. If it doesn't, click **Browse...** and choose the folder
   with `Spider-Man Web of Shadows.exe` in it, usually
   `C:\Program Files (x86)\Activision\Spider-Man - Web of Shadows\image\pc`.
4. **Iron Man (optional).** See [Getting Iron Man](#getting-iron-man). Leave the field empty to install without him.
5. **Miles Morales (optional).** See [Getting Miles Morales](#getting-miles-morales-for-player-2). Leave the field
   empty and player 2's Spider-Man looks like Spider-Man.
6. **Daredevil and Captain America (optional).** See
   [Getting Daredevil and Captain America](#getting-daredevil-and-captain-america). Leave the field empty to install
   without them.
7. Click **Install**. Windows asks once for administrator rights, because the game folder is in Program Files.
8. Start the game the way you always do.

What Setup changes:

- **The game folder:** adds `dinput8.dll`, a small loader that starts the mod. If another mod already had a
  `dinput8.dll` there, it's kept as `dinput8_chain.dll` and still loads.
- **`Documents\WoS Co-op\`:**
  - `bin\` holds the mod, its settings (`wos_coop.ini`) and a copy of Setup for uninstalling.
  - `ironman\` holds Iron Man's files, if you gave Setup your disc.
  - `models\miles.p2m` is player 2's Miles, if you gave Setup the Miles mod.
  - `daredevil\` holds Daredevil's and Captain America's files, if you gave Setup your disc.
  - `hud\` holds pictures of them and Iron Man for the HUD and the character menu. Setup draws them from those files.
  - It also holds a read-me and the mod's log.
- **Windows' list of installed apps:** a "WoS Co-op" entry.

Installing a newer version later keeps your `wos_coop.ini`. The new defaults go next to it as
`wos_coop_default.ini`. Setup only changes yours to switch on a character you just gave it the files for.

## Getting Miles Morales for player 2

Miles' model is somebody else's mod, so **it isn't in this download**: you download it from its own page and Setup
builds player 2's Miles from it.

1. **Download the mod:** [Beenox's Miles Morales (Edge of Time and TASM2)](https://www.nexusmods.com/spidermanwebofshadows/mods/306)
   on Nexus Mods, by FredBon21. On its **Files** tab, the main file is **BeenoxMilesMorales**, a `.zip` of about
   15 MB. You need a free Nexus Mods account to download. The two optional suit styles on that tab (Black and
   Purple, Into the Spider-Verse) work too.
2. **You don't need to install it with a mod manager.** If you do, player 1 becomes Miles too. Setup only needs the
   `.zip` as you downloaded it.
3. **In Setup's Miles Morales field**, click **Browse...** and choose the `.zip`. You can also choose any file in the
   folder you extracted it to. The line under the field should say *"Found the Miles mod's model (6 textures)"*.
4. **Click Install.** Setup builds `Documents\WoS Co-op\models\miles.p2m` from the mod and your game's own files.
   That's about 13 MB and takes under a second.

Player 1 stays Spider-Man. Player 2 is Miles whenever he plays Spider-Man; the other characters look like
themselves.

Already installed WoS Co-op? Run the new Setup, fill in the Miles field, and click
**Install**. Your settings are kept, and Setup switches player 2 to Miles in them.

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

## Getting Daredevil and Captain America

**This download contains nothing from Marvel: Ultimate Alliance 2.** Setup builds their files on your PC from your own
copy of the game for the **Xbox 360**. Only the Xbox 360 version's files work.

1. **Get your disc's files onto your PC**, as a disc image (`.iso`) or extracted to a folder, the same way as for
   Iron Man. Setup reads two files in `packages\generated`: `daredevil_0201.pak` and `captainamerica_0701.pak`.
2. **In Setup's Daredevil and Captain America field**, click **Browse...** and choose either the `.iso`, or
   `daredevil_0201.pak` inside the extracted folder. The line under the field should say *"Found Daredevil and Captain
   America in their game's files"*.
3. **Click Install.** Setup converts them into `Documents\WoS Co-op\daredevil`. That's about 16 MB and takes a few
   seconds.

Already installed the mod without them? Run Setup again, fill in only this field, and click **Install**. Your settings
are kept, and Setup adds the two to player 2's characters.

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
| **'** | Player 1 switches between Spider-Man and Daredevil |
| **;** | Player 1 switches between Spider-Man and Captain America |

The other F-keys (F2, F6, F8 to F11) are experimental or developer tools. Leave them alone.

### Player 1

- **Character menu:** hold **Back / Share** on controller 1 for about half a second. The **D-pad** or **left stick**
  moves, **A / Cross** picks, and **B / Circle** or **Back / Share** closes it. A short press still opens the game's own
  menu. The menu shows Spider-Man and the characters Setup made the files for, and it works without player 2 too.
- **On the keyboard:** press a character's key above, and the same key again to go back to Spider-Man.
- **As Spider-Man:** the game's own controls, unchanged, on controller 1 or keyboard and mouse.

### Player 2 (controller 2)

| Button | What it does |
|---|---|
| Right stick | Player 2's own camera |
| **Back / Share**, tap | Next character: Spider-Man → Iron Man → Daredevil → Captain America → Wolverine → Black Cat → Luke Cage → Moon Knight → Spider-Man |
| **Back / Share**, hold 1 second | Player 2 comes to player 1 |

Characters whose files are missing are skipped. So is one player 1 is using already: there's one Iron Man at a time,
and one of Daredevil and Captain America (while one player is Daredevil, the other can't be Captain America).

- **As Spider-Man:** the game's normal controller controls. He's Miles Morales if Setup made Miles.
- **As Iron Man, Daredevil or Captain America:** the same controller buttons as player 1 (below), on controller 2.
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

### Daredevil and Captain America (either player)

Player 1 can also use the keyboard keys. Player 2 uses controller 2.

| Action | Xbox | PlayStation | Keyboard / mouse (player 1) |
|---|---|---|---|
| Combo (keep pressing) | **X** | **Square** | left mouse |
| Air slam, while jumping, falling or swinging | **X** | **Square** | left mouse |
| Charged air slam: he winds up in the air first | **X** held | **Square** held | left mouse held |
| Dodge (where the stick points) | **B** | **Circle** | **keypad 0** |
| Block | **LB** held | **L1** held | **keypad 5** |
| Power 1 | **LB + X**, or D-pad left | **L1 + Square**, or D-pad left | **keypad 1** |
| Power 2 | **LB + Y**, or D-pad up | **L1 + Triangle**, or D-pad up | **keypad 2** |
| Power 3 | **LB + B**, or D-pad right | **L1 + Circle**, or D-pad right | **keypad 3** |
| Power 4 | **LB + A**, or D-pad down | **L1 + Cross**, or D-pad down | **keypad 4** |

Moving, jumping and climbing walls are Spider-Man's own. Daredevil also swings with Spider-Man's buttons, on his billy
club's cable. Captain America doesn't swing.

| Power | Daredevil | Captain America |
|---|---|---|
| 1 | **Baton Whip**: lashes out on its cable and knocks enemies back | **Shield Throw**: bounces between enemies and comes back |
| 2 | **Radial Lash**: whirls the cable around him | **Shield Swipe**: a heavy swipe with the shield |
| 3 | **Binding Bola**: ties up the enemy in front | **Shield Charge**: charges through the enemy in front |
| 4 | **Fearless Dive**: leaps at an enemy; some hits miss him for a while after | **Heroism**: heals both players and makes his powers stronger for a while |

## Settings

Open `Documents\WoS Co-op\bin\wos_coop.ini` with Notepad. Each setting is explained above it. Some examples:

- `[split] Layout=1` puts the players side by side instead of top and bottom.
- `[p2] Characters=` sets which characters player 2's Share button goes through, and in what order.
- `[p2] Model=miles` makes player 2's Spider-Man Miles. Leave it empty (`Model=`) for the usual Spider-Man.
- `[p1] ShareMenu=0` turns player 1's character menu off.
- `[daredevil] CapSwing=1` lets Captain America swing.
- `[ironman] Suit=` sets the suit Iron Man starts in (`IronMan`, `IronMan_Extremis`, `IronMan_HulkBuster`, ...).

## If something goes wrong

The mod writes what it does to **`Documents\WoS Co-op\wos_coop_log.txt`**. The run before is
`wos_coop_log_prev.txt`. When you report a problem, attach that file and say what happened.

- **F7 does nothing.** Make sure you're in the open city, not in a menu or a cutscene. Check that Setup said your
  game is version 1.0. The log's first lines say whether the mod recognized your game.
- **Controller 2 doesn't work.** It has to be an XInput controller. For a PlayStation controller, use DS4Windows or
  Steam Input.
- **Iron Man, Daredevil or Captain America doesn't appear.** Run Setup again with that game's disc in their field.
- **Player 2 looks like Spider-Man, not Miles.** Run Setup again with the Miles mod's `.zip` in the Miles Morales
  field, and check that `[p2] Model=miles` is in your settings.
- **The game stops for a moment.** If you use the Treyarch Mod Manager's WOSTK, its menu and phone pause the game
  while they're open.

## Uninstalling

Use **Windows Settings > Apps > Installed apps > WoS Co-op > Uninstall**, or run Setup again and click
**Uninstall**.

- The loader leaves the game folder. If another mod's `dinput8.dll` was there, it's put back.
- The characters' files that Setup made are removed.
- Setup asks whether to keep your settings. Your logs stay.

## Not included

- **Venom** made from *Ultimate Spider-Man*'s model needs files converted from that game, so it's off.
- **Player 1's own suit** (`[p1] Model`) needs a suit mod's files, so it's off.

## Disclaimer

WoS Co-op is an unofficial fan project. It isn't affiliated with or endorsed by Activision, Marvel, Treyarch, Shaba
Games, Beenox, SEGA or Vicarious Visions. It contains no files from *Spider-Man: Web of Shadows*, *Iron Man* or
*Marvel: Ultimate Alliance 2*, and none from the Miles Morales mod. You need your own copies of the games. Player 2's Miles is FredBon21's
[Beenox's Miles Morales](https://www.nexusmods.com/spidermanwebofshadows/mods/306) mod, with the *Edge of Time* model
ported by BatuTH. Thanks to the HavokLib project, whose notes on Havok's animation compression helped with reading
the animations.
