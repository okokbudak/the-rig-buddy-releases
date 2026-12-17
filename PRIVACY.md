# The Rig Buddy – Privacy Policy

Version 1.0 · effective 18 December 2026 · [Türkçe](privacy/PRIVACY_tr.md) · [Deutsch](privacy/PRIVACY_de.md) · [Русский](privacy/PRIVACY_ru.md) · [Português](privacy/PRIVACY_pt.md) · [Español](privacy/PRIVACY_es.md) · [Français](privacy/PRIVACY_fr.md)

The Rig Buddy is made by Orhan Kökbudak ("we"). This policy explains what The Rig Buddy for Windows and its mobile app do with data. The Turkish text is the original; this one and the others are translations.

## In short

- There are no accounts, no analytics, no advertising and no tracking.
- **We receive no personal data from the apps.** Nothing about you, your computer or your games is sent to us.
- Your data stays on your own computer and on the mobile devices you pair with it on your own network.
- The Windows app goes online only for two things: its updates (from GitHub) and, while you listen to an internet radio station in the game, that station's song title.

## What stays on your computer

The Windows app keeps these in `%APPDATA%\The Rig Buddy` on your PC:

- **Settings:** the game folders, the folder for the maps, the language, the theme, start with Windows, the wheel buttons you chose.
- **Paired devices:** a random ID for each paired mobile device and when it was paired and last seen. No device name, phone number or hardware ID.
- **Licence acceptance:** the version of the licence agreement you accepted and when.
- **Log:** what the app did, with errors; it includes the local network address (such as 192.168.1.20) of a device that asked to pair.
- **Maps and caches** built from your installed game.

To show your data on the tablet, the app **reads** your game's files and your save games (your profile's name, company, money, truck, trailers, jobs and similar). It never changes them and never sends them anywhere except to the devices you paired.

## What stays on your mobile device

The mobile app keeps the PC's address, its random device ID, its settings (language, theme, units, route preference, menu order), the licence version you accepted and when, and the maps it downloaded from your PC. The app itself makes no connection to the internet: its maps and data come from your PC. It asks only for the network permissions it needs to reach your PC on your local network.

## Your local network

While it runs, the Windows app answers on your local network: TCP ports 62840 and 62843, and UDP port 62846, where it tells a mobile app looking for it the PC's name. A new mobile device can use it only after you allow it in the Windows app. Data between your PC and your paired devices travels **on your local network only and is not encrypted**, so use The Rig Buddy only on networks you trust, such as your home network, and do not forward these ports to the internet. You can remove every pairing in the Windows app at any time.

## What goes online, and who sees it

- **Updates.** The Windows app checks GitHub for a new version and downloads it from there. GitHub, Inc. sees your IP address and technical details of the request (such as the app's user agent), under the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). The same applies when you open the download page.
- **Radio song titles.** When you listen to an internet radio station in the game, the Windows app connects to that station's stream to read the song now playing. The station (which you chose in the game) sees your IP address, under its own policy.

We do not see or receive any of this.

## Legal basis and your rights

Because we receive no personal data from the apps, we are not processing your personal data as a data controller under the Turkish Personal Data Protection Law No. 6698 (KVKK) or the EU General Data Protection Regulation (GDPR) when you use them; the data above is processed on your own devices, under your control. GitHub and radio stations process the data they see as independent controllers.

If you contact us (for example through an issue on the download page), we see what you write there and your GitHub account, and we use it only to answer you. Do not post personal data in a public issue. You can ask us what we hold about you, ask us to correct or delete it, and complain to your data protection authority (in Türkiye, the Personal Data Protection Authority, KVKK).

## Deleting your data

- **Windows:** uninstall The Rig Buddy, then delete the folder `%APPDATA%\The Rig Buddy`. In the app, "Forget pairings" removes every paired device.
- **Mobile:** uninstall the app, or clear its storage in Android's settings.

## Children

The Rig Buddy is a tool for truck simulation games and is not directed at children. It collects no data from anyone.

## Changes

If this policy changes, its version and date change here and the change is described on the download page.

## Contact

Through the download page: <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
