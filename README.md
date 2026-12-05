<p align="center">
  <img src="docs/icon.svg" alt="" width="128" height="128">
</p>

<h1 align="center">Parcel for Linux</h1>

<p align="center">
  Every system update in one tray dropdown, with passwords, questions and progress in one window.
</p>

<p align="center">
  <a href="https://github.com/crazycacti/parcel-for-linux/releases/latest">Download</a>
</p>

<p align="center">
  <img src="docs/window.png" alt="The Parcel window listing 12 available updates with package icons and version changes" width="640">
</p>

## Install

### Arch Linux

```bash
curl -LO https://github.com/crazycacti/parcel-for-linux/releases/latest/download/parcel-updater-x86_64.pkg.tar.zst
sudo pacman -U parcel-updater-x86_64.pkg.tar.zst
```

Install `pacman-contrib` as well, because official update checks need it:

```bash
sudo pacman -S --needed pacman-contrib
```

The package is built against current Arch libraries. If a later system update stops Parcel from starting, install the newest release.

### Other distributions

Parcel also runs on Debian, Ubuntu, Fedora and openSUSE, but there are no packages for them yet.

## What it does

- Checks the official repositories, the AUR, Flatpak, firmware and Plasma add-ons.
- Shows one progress bar across every package and step, with a package count and time left.
- Asks for your password or an answer in its own window when a tool needs one.
- Warns about unread Arch news, low disk space, a full `/boot` and a low battery before an upgrade.
- Explains common failures, such as an old keyring, conflicting files or a bad AUR checksum.
- Suggests a restart when one is needed, and lists `.pacnew` files, orphaned packages and cache size.
- Holds a package back when you need to, and always upgrades the whole system, because [Arch doesn't support partial upgrades](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported).

<p align="center">
  <img src="docs/dropdown.png" alt="The tray dropdown listing updates with an Upgrade button" width="268">
  <img src="docs/upgrade.png" alt="An upgrade in progress, showing packages done and the time left" width="478">
</p>

## Everyday use

| Action | Result |
| --- | --- |
| Click the tray icon | Open the dropdown |
| Middle-click the tray icon | Check now |
| Right-click the tray icon | Open the menu, including Quit |
| Close the window | Parcel keeps running in the tray |

From a terminal:

```bash
parcel --check
parcel --minimized
parcel --version
```

## Requirements

- Arch Linux or a derivative on x86_64
- KDE Plasma 6 for the tray dropdown; on other desktops the tray icon opens the window
- An AUR helper (paru, yay or pikaur) for AUR updates

## Privacy

Parcel sends no telemetry and has no account. When the matching options are on, your IP address and a client name reach archlinux.org (news), your package mirrors, aur.archlinux.org (through your AUR helper), the KDE Store (with the IDs of your installed widgets), your Flatpak remotes and the LVFS.

## Feedback

Found a bug or want something added? [Open an issue](https://github.com/crazycacti/parcel-for-linux/issues).

## License

MIT. See [LICENSE](LICENSE).
