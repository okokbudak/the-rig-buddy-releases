# Security

## Reporting a problem

If you find a security problem in The Rig Buddy, please report it privately: on this repository's **Security** tab,
choose **Report a vulnerability**. Do not open a public issue with the details. Say what you found, how to reproduce
it, and which version you use (*Settings → Updates* in the app). You will get an answer there; a fix comes as an
update of the app.

## Supported versions

Only the latest version is supported. The Windows app updates itself; the mobile app should be kept up to date too.

## How The Rig Buddy is built to be safe

- **Made for your local network.** The Windows app's services (TCP 62840 and 62843, UDP 62846) are for the devices
  on your local network: allow them in Windows Firewall on private networks only, and do not forward these ports to
  the internet. The data between the PC and your devices is not encrypted, so use the app on networks you trust.
- **Pairing needs your approval.** A new phone or tablet can see the game data, press keys in the game (the button
  box, only while the game's window is in front) or control your music player only after you allow it in the
  Windows app. *Overview → Forget pairings* removes every paired device.
- **Updates.** The app downloads updates only from this repository's releases over HTTPS and checks each download
  against the SHA-512 published with it before installing it.
- **Unsigned installer.** The installer is not signed with a code-signing certificate yet. Download it only from
  this page, and compare its SHA-256 with the one in the release's notes
  (PowerShell: `Get-FileHash .\The-Rig-Buddy-Setup-x.y.z.exe`).
- **Game plugin.** The installer adds only its own plugin (`therigbuddy-telemetry.dll`) to the games' plugin folders,
  and uninstalling removes only that file. Your save games are read, never changed.
