<p align="center">
  <img src="images/logo.png" alt="The Rig Buddy" width="160">
</p>

<h1 align="center">The Rig Buddy</h1>

<p align="center">
  <b>Your phone or tablet as a truck's second screen for Euro Truck Simulator 2 and American Truck Simulator.</b><br>
  Live navigation, dashboard, jobs, music and a button box, all fed by the PC you drive on.
</p>

<p align="center">
  <a href="https://github.com/okokbudak/the-rig-buddy-releases/releases/latest"><b>⬇ Download here</b></a>
  &nbsp;·&nbsp; Windows 10 / 11 (64-bit) &nbsp;·&nbsp; free &nbsp;·&nbsp; <a href="LICENSE">licence</a>
</p>

<p align="center">
  <img src="images/overview.png" alt="The Rig Buddy for Windows" width="860">
</p>

---

## What it does

The Rig Buddy has two parts:

- **The Rig Buddy for Windows** (this download) runs on the PC next to the game. It reads the game's own map from
  your installation, plans routes, follows your truck through the game's telemetry and serves all of it to your
  mobile devices on your home network.
- **The mobile app** (Android) is the screen on your desk or dashboard. It finds the PC by itself and shows:
  - a live **map with turn-by-turn navigation** on the game's real roads, with company logos, closed roads and
    direction arrows, re-routing when you leave the route;
  - the **vehicle**: speed, gear, fuel, AdBlue, temperatures, pressures, damage, lights;
  - **jobs** from your save game, ready to route to with one tap (freight and bus lines);
  - your **profile**: level, money, distance driven;
  - **music**: what plays on the PC (Spotify, a browser…) with its own volume, or the in-game radio;
  - a **button box**: big buttons that press your own key bindings in the game.

Both games are supported. Everything works in metric, US or UK units, and in seven languages: English, Türkçe,
Deutsch, Русский, Português, Español and Français.

No account, no cloud: your game, your saves and your map stay on your PC and your network.

## Requirements

- Windows 10 or 11, 64-bit.
- Euro Truck Simulator 2 and/or American Truck Simulator, installed (Steam).
- A phone or tablet with the mobile app, on the **same Wi-Fi or network** as the PC.
- About 500 MB of free disk space: the app and the maps it builds from your game (about 200 MB a game).

## Download

**[Download here](https://github.com/okokbudak/the-rig-buddy-releases/releases/latest)**: open the latest release
and click **The-Rig-Buddy-Setup-x.y.z.exe** under *Assets*.

Once installed, the app updates itself: you never need to come back here for a new version.

## Install

1. Run **The-Rig-Buddy-Setup-x.y.z.exe**.
2. **If Windows shows "Windows protected your PC"**: click **More info**, then **Run anyway**.
   The installer is not signed with a paid code-signing certificate yet, so Windows does not know the publisher.
   Download it only from this page. To check that your file is the one published, compare its SHA-256 (in
   PowerShell: `Get-FileHash .\The-Rig-Buddy-Setup-x.y.z.exe`) with the one in the release's notes. You may see
   this warning again for a new version you download by hand (updates from inside the app do not ask).
3. Read and accept the licence agreement (from version 0.1.9 on; the app asks again when the agreement changes).
4. Choose the folder (the default, in your user folder, needs no administrator rights) and click **Install**.
5. The installer puts the Rig Buddy telemetry plugin into every ETS2 and ATS it finds through Steam
   (`bin\win_x64\plugins`). If a game lives in a folder only administrators may change (such as Program Files),
   Windows asks once for permission.
6. If Windows Firewall asks whether The Rig Buddy may use your networks, **allow private networks**: this is how
   your mobile devices reach the PC.

The app starts, and opens with a shortcut on the desktop and in the Start menu from then on.

## First start

The first time, the app **builds the map from your own game** (no game data comes with the app). This takes a few
minutes, once per game, and again only when the game updates. You can follow it in the window:

<p align="center">
  <img src="images/map-building.png" alt="The map being built" width="760">
</p>

When it is done, *System* says **Ready**.

Then start the game. On its first start with the plugin, the game shows a message about **advanced SDK features**
(the telemetry plugin): click **OK**. The top bar turns to **TELEMETRY: RUNNING** and the game's name.

> Playing both games? The app follows the one you drive: when you start the other game, it switches to it by itself
> and builds that game's map if needed.

## Connect your phone or tablet

1. Connect the phone or tablet to the same Wi-Fi as the PC.
2. Open the mobile app and accept its licence agreement. It finds the PC on the network and asks to pair.
3. If it does not find it, type the address shown under **Mobile devices connect to this address** (Overview) in
   the app's settings.
4. On the PC, The Rig Buddy shows **A device asks to pair** with the device's network address (Windows also shows
   a notification). Click **Allow** if it is your own phone or tablet, **Refuse** if not (from version 0.1.9 on).

A device pairs once and stays paired across restarts. *Overview → Forget pairings* removes every paired device;
they ask again the next time they connect.

## The window

### Overview

The state of everything at a glance (see the picture at the top):

| | |
|---|---|
| **Telemetry stream** | *Running* while a game is sending data, and which game. |
| **Mobile devices** | How many are connected, and the PC's address. |
| **System** | *Ready*, or what the app is doing (building the map, starting). |
| **Copy** | Copies the PC's address. |
| **Open logs** | Opens the log folder, for when something goes wrong. |
| **Restart** | Restarts the services (navigation, mobile data, game data). |
| **Exit** | Closes the app completely. |

The five tiles below show each service: *Map engine*, *Navigation and routes*, *Mobile device data and map*,
*Found on the network* and *Game data*. Green is working; yellow is starting or busy; red needs a look (the
reason is written on the tile and in the events).

**Events** (the button at the top right) shows or hides the list of what the app did, newest last.

### Settings

<p align="center">
  <img src="images/settings.png" alt="Settings" width="860">
</p>

**Game and map**

- **Game**: Euro Truck Simulator 2 or American Truck Simulator. The app also switches by itself to the game you
  start.
- **Game folder**: found through Steam. *Change…* if your game is elsewhere.
- **Map files**: where the maps built from your game are kept. *Change…* to move them to another drive.

**General**

- **Language**: the window's language (the mobile app has its own setting).
- **Theme**: dark or light.
- **Start with Windows**: starts the app hidden in the tray when you log in, so it is ready before the game.

**Wheel buttons**

Switch the screens of your mobile devices (map, vehicle, jobs, music…) with a button on your wheel or any game
controller, even while the game is in front:

1. Click **Learn** next to *Next screen*.
2. Press the button on your wheel within 10 seconds.
3. Do the same for *Previous screen*. **Clear** unbinds a button.

The screens follow the order of the mobile app's side menu (you can change it in the app's settings).

**Updates**

The app checks for a new version by itself and downloads it in the background. When it is ready, a
**vX.Y.Z ready · restart** button appears at the top; the update also installs when you exit the app.
*Check for updates* checks now.

### The tray

Closing the window keeps The Rig Buddy running in the tray (by the clock), so your devices stay connected. Click
the tray icon to open the window; right-click it to **restart the services** or **exit**.

## Uninstall

*Windows Settings → Apps → Installed apps → The Rig Buddy → Uninstall.* The game plugins are removed with it.
The maps built from your game stay in the *Map files* folder until you delete it.

## Troubleshooting

| | |
|---|---|
| **The phone or tablet does not find the PC** | Same Wi-Fi? Allowed on private networks in Windows Firewall? Type the address from *Overview* in the app's settings. Guest networks often keep devices apart. |
| **TELEMETRY: WAITING while the game runs** | The plugin is missing from the game: reinstall The Rig Buddy, or check that *Game folder* points at your game. The game must be told *OK* on its SDK message. |
| **"No map file"** | The map is still being built (see the events), or the *Game folder* is wrong. |
| **The game crashes at start** | Try once without other plugins or graphics mods in `bin\win_x64` to find the one at fault. |
| **Anything else** | *Overview → Open logs*, and send the latest log with what happened. |

## Licence, privacy and security

The Rig Buddy is free to use and proprietary: see the licence agreement (version 1.0). It is made in Turkish, and
the [Turkish text](LICENSE) is the binding one; translations: [English](licence/license_en.txt),
[Deutsch](licence/license_de.txt), [Русский](licence/license_ru.txt), [Português](licence/license_pt_PT.txt),
[Español](licence/license_es.txt), [Français](licence/license_fr.txt). It is built with open-source components, credited with
their licences in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). From version 0.1.9 on, the installer shows the
agreement for you to accept, and puts both files in the installation folder (under `resources`).

The [privacy policy](PRIVACY.md) says what the apps keep and where: there are no accounts and no analytics, and we
receive no personal data. To report a security problem, see [SECURITY.md](SECURITY.md).

## Network

The app's services are for your local network: TCP **62840** (navigation), TCP **62843** (mobile data and map) and
UDP **62846** (finding the PC); allow them in Windows Firewall on private networks only. The data between the PC and your devices is not encrypted, so use it on networks you
trust, such as your home network, and do not forward these ports to the internet. It goes online only to check this
page for updates and, while you listen to an internet radio station in the game, to read the song title from the
station's stream (GitHub and the station see your IP address). Nothing about you, your PC or your saves is sent to
us.

The Rig Buddy is for simulation only: do not use it, or anything it shows, to drive or find your way in a real
vehicle.

---

<p align="center">
  <sub>The Rig Buddy is not affiliated with SCS Software. Euro Truck Simulator 2 and American Truck Simulator are
  trademarks of SCS Software.<br>This repository holds the installers and updates only; the source is not published here.</sub>
</p>
