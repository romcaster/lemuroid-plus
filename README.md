# Lemuroid + (Android TV / Chromecast build)

An unofficial build of [Lemuroid](https://github.com/Swordfish90/Lemuroid) that **actually finds your ROMs on Android TV** — including Chromecast with Google TV.

![Lemuroid + on Chromecast with Google TV — game systems (Arcade, Atari 2600, Nintendo, PlayStation) found by the whole-disk scan](screenshot.png)

![Street Fighter II': Champion Edition running on the Chromecast via the FBNeo arcade core — a ROM dropped on the USB drive and picked up by the scan](screenshot-game.png)

## The problem this fixes

On Android TV, stock Lemuroid only scans its own private folder. Games you copy to a USB drive, to `Download`, or anywhere else on the device stay **invisible**. And because Android 11+ locks storage down (scoped storage), Android TV has no working folder picker either — so there's no way to point Lemuroid at your ROMs. You're stuck.

This build fixes exactly that.

## What's different from stock Lemuroid

- **Whole-disk ROM scan.** With "All files access" granted, it scans your entire shared storage (skipping the `Android/` system folder). Drop ROMs *anywhere* — internal, USB drive, `Download` — hit **Scan (↻)**, done.
- **Removed the dead "choose folder" tile** on the TV home screen. Android TV has no system folder picker, so that button just threw an error — the whole-disk scan replaces it.
- **Renamed "Lemuroid +"** and installs as a separate app id (`com.swordfish.lemuroid.debug`), so it lives happily **alongside** the official Lemuroid.

Everything else is stock upstream Lemuroid — same emulators, same cores, same UI, same look.

## Install (sideload via ADB)

This is not on the Play Store — you sideload it. On the TV: **Settings → System → About → tap "Build" 7 times** to unlock Developer options, then turn on **Wireless debugging**.

From a computer with [ADB / platform-tools](https://developer.android.com/tools/releases/platform-tools):

```bash
# pair + connect (code & ports come from the TV's Wireless debugging screen)
adb pair <TV-IP>:<pairing-port> <code>
adb connect <TV-IP>:<connect-port>

# install
adb -s <TV-IP>:<port> install -r Lemuroid-plus.apk

# grant whole-disk access (required for the full ROM scan)
adb -s <TV-IP>:<port> shell appops set com.swordfish.lemuroid.debug MANAGE_EXTERNAL_STORAGE allow
```

Then open **Lemuroid +**, put ROMs anywhere on the device, and hit **Scan (↻)**.

## Adding games

- **Consoles (NES / SNES / GBA / N64 / PSX …)** are recognized by file content — the folder doesn't matter.
- **Arcade (FBNeo / MAME) is picky:** the game must sit in a path containing `fbneo` (or `mame2003plus`) **and** have a database-correct name, e.g. `.../fbneo/robocop.zip`.
- New games appear after **Scan (↻)** from the home screen — restarting the app does **not** rescan.

## Build from source

This is upstream Lemuroid plus a small patch ([`lemuroid-plus.patch`](lemuroid-plus.patch)).

- Base: [Swordfish90/Lemuroid](https://github.com/Swordfish90/Lemuroid) at commit `53752bf`
- Apply `lemuroid-plus.patch`, then build the `assembleFreeBundleDebug` variant (JDK 17, Android SDK 35). See Lemuroid's own build docs for the toolchain setup.

## License & credit

Lemuroid is created by [Filippo Scognamiglio (Swordfish90)](https://github.com/Swordfish90) and licensed under **GPL-3.0**. This is an **unofficial community build**, not affiliated with or endorsed by the original author. It stays under GPL-3.0 — see [LICENSE](LICENSE). The complete corresponding source is the upstream commit above plus `lemuroid-plus.patch`.
