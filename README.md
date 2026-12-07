<p align="center">
  <img src="assets/banner.svg" alt="EdgeStart: your installed games by touch on the CORSAIR XENEON EDGE" width="100%">
</p>

# EdgeStart

**EdgeStart** puts the games installed on your PC on your **CORSAIR XENEON EDGE** touchscreen: their covers, a sheet
for each one with your playtime and last session, a **Play** button, and a timer while you play. **Steam**, **Epic
Games**, **Battle.net**, **Riot Client**, **Ubisoft Connect**, **GOG**, **Rockstar Games**, the **EA app**, **Xbox /
Microsoft Store**, **Amazon Games**, **HoYoPlay**, the **RSI Launcher** (Star Citizen), **Roblox** and **Minecraft**
(with your Prism Launcher, PolyMC and ATLauncher instances), found by themselves, nothing to set up.

It is an **Edge** for [Raidtech Edge](https://github.com/raidoudou/raidtech-edge), the free touch hub for the Xeneon
Edge, installed in one tap from its **Store**.

<p align="center">
  <img src="assets/edgestart-demo.gif" alt="EdgeStart on the Xeneon Edge: sorting the library, a game's sheet, Play and its timer, the island on the home screen, then the Carousel and Cartridges views" width="100%">
</p>

<p align="center"><sub>Demo with made-up games and covers. <a href="assets/edgestart-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## What it does

- **Your library**: every game installed with one of these launchers, with its cover, playtime, last played date and
  size on disk, and its launcher on its sheet. Steam's favorites and hidden games are kept; tools (Lossless Scaling,
  …) stay out of the way.
- **Shelves**: Recent, Playtime, A–Z, and Hidden for the games you set aside.
- **A sheet per game**: big art, playtime, last played, size, Favorite and Hidden switches, and **Play**.
- **Play**: starts the game through its launcher and brings its window to the front when it opens. Already
  running? The button becomes **Bring to front**. A game started outside the Xeneon is found too.
- **While you play**: the game is marked as playing with its timer, and EdgeStart counts the session in your playtime.
  On the other pages of the Xeneon, its **Edge Island** shows the game's art behind its cover, the name and the
  clock; next to other islands it shrinks to the round cover and the time played. Tap it to come back. With Raidtech
  Edge Hub 0.16.1 or later, the hub draws it with the other Edges' islands and keeps it off buttons and text; set it
  up in the control panel's **Edge Islands** card (tap the time at the bottom of the dock).
- **Surprise me**: picks a game for you, more likely one you haven't played for a while.
- **Settings**: six views, Animations on or off, and **Console keys** for buttons drawn as keys that sink when
  pressed. Works with the Xeneon lying or standing.

## Views

<table>
  <tr>
    <td width="50%"><img src="assets/featured.png" alt="Featured view: the last game played big with its Play button, the others in two rows beside it"><br><b>Featured</b>: your last game big, Play right there</td>
    <td width="50%"><img src="assets/grid.png" alt="Full grid view: wide banners of every game"><br><b>Full grid</b>: wide banners, the whole library at once</td>
  </tr>
  <tr>
    <td><img src="assets/shelf.png" alt="Shelf view: a row of large covers"><br><b>Shelf</b>: a row of covers, a grid standing up</td>
    <td><img src="assets/carousel.png" alt="Carousel view: one big cover in the middle with its name and Play, the others on each side"><br><b>Carousel</b>: one big cover in the middle, swipe for the next</td>
  </tr>
  <tr>
    <td><img src="assets/list.png" alt="List view: one line per game with playtime, last played, size and a Play button"><br><b>List</b>: one line per game, with its facts and Play</td>
    <td><img src="assets/cartridges.png" alt="Cartridges view: games as cartridges in a rack, one inserted into a gray retro console whose screen shows the game"><br><b>Cartridges</b>: slide a cartridge into the console</td>
  </tr>
</table>

**Cartridges** is the special one: tap a game and its cartridge flies into the console, whose screen lights up with
the game. Tap the cartridge or **EJECT** to take it out. Hold a cartridge in the rack to look at it up close and tilt
it like a trading card. A favorite is a gold edition, with a foil label a rainbow glint crosses.

## A game's sheet

<p align="center">
  <img src="assets/sheet.png" alt="A game's sheet: the game's art across the screen, its name, playtime, last played, size, Favorite and Hidden switches and a big Play button" width="100%">
</p>

## Settings

<p align="center">
  <img src="assets/settings.png" alt="Settings: a card per view with a drawing of it, and the Animations and Console keys switches" width="100%">
</p>

<p align="center">
  <img src="assets/console-keys.png" alt="Featured view with Console keys on: brass keys with a lip, the shelves in a sunken tray" width="100%">
</p>

<p align="center"><sub>Console keys on.</sub></p>

## Standing

<p align="center">
  <img src="assets/standing.png" alt="EdgeStart with the Xeneon standing: the shelf as a grid of covers, three per row, and the dock at the bottom" width="240">
</p>

## Install

1. Install **[Raidtech Edge Hub](https://github.com/raidoudou/raidtech-edge/releases/latest)** on your PC (Windows 10
   or 11, no iCUE needed), version 0.12.4 or later.
2. On the Xeneon, open the **Store**, pick **EdgeStart**, tap **Install**.
3. That's it: your games show up by themselves, and the list follows what you install or uninstall.

Updates come through the Store.

## Privacy

EdgeStart reads the launchers' own files on your PC to list your games and find their art, and never writes to them.
Steam covers come from Steam's own cache; for an Epic game, the cover is downloaded once from the image address Epic's
launcher already lists for it; when a launcher keeps no cover, it comes from the game's Steam store page, and for Star
Citizen and Roblox, which Steam does not sell, from a fixed picture on SteamGridDB's image server. Covers are
then kept on your PC. No account, no sign-in, nothing sent about you. Your favorites, hidden games, view and playtime
stay in the hub's folder on your PC. The Xeneon only sends a game's id: the hub looks it up in its own list and never
runs anything else.

## Logo

<p>
  <img src="assets/logo.svg" width="96" alt="EdgeStart logo in color">
  &nbsp;
  <img src="assets/logo-mono.svg" width="96" alt="EdgeStart logo in one color">
</p>

A gamepad's directional cross on a brass tile. In color in the Edges app and the Store; in one color
(`assets/logo-mono.svg`, `currentColor`) in the dock and on the home screen.

## Source code

EdgeStart is built from the [Raidtech Edge repository](https://github.com/raidoudou/raidtech-edge)
([`modules/edgeplay`](https://github.com/raidoudou/raidtech-edge/tree/main/modules/edgeplay)), because it shares the
hub's packages. The files the Store installs are in the
[catalogue](https://github.com/raidoudou/raidtech-edge-modules/tree/main/modules/edgeplay), each one checked against
its SHA-256 before it is installed.

Bugs and ideas: [issues](https://github.com/raidoudou/edgestart/issues). Changes: [CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE). Steam is a trademark of Valve Corporation, Epic Games is a trademark of Epic Games, Inc.; Battle.net,
Riot Client, Ubisoft Connect, GOG, Rockstar Games, EA app and Xbox belong to their owners. CORSAIR and XENEON are
trademarks of CORSAIR. EdgeStart is not affiliated with any of them. The games in the pictures above are
made up.
