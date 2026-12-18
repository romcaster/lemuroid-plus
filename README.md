# Lemuroid + (Android TV / Chromecast build)

An unofficial build of [Lemuroid](https://github.com/Swordfish90/Lemuroid) that **actually finds your ROMs on Android TV** — including Chromecast with Google TV.

![Lemuroid + on Chromecast with Google TV — game systems (Arcade, Atari 2600, Nintendo, PlayStation) found by the whole-disk scan](screenshot.png)

## The problem this fixes

On Android TV, stock Lemuroid only scans its own private folder. Games you copy to a USB drive, to `Download`, or anywhere else on the device stay **invisible**. And because Android 11+ locks storage down (scoped storage), Android TV has no working folder picker either — so there's no way to point Lemuroid at your ROMs. You're stuck.

This build fixes exactly that.

## What's different from stock Lemuroid

- **Whole-disk ROM scan.** With "All files access" granted, it scans your entire shared storage (skipping the `Android/` system folder). Drop ROMs *anywhere* — internal, USB drive, `Download` — hit **Scan (↻)**, done.
- **Removed the dead "choose folder" tile** on the TV home screen. Android TV has no system folder picker, so that button just threw an error — the whole-disk scan replaces it.
- **Game covers work again.** Lemuroid loads box art from `thumbnails.libretro.com`, which now returns 404 for every image — so stock Lemuroid shows blank tiles. This build loads covers from libretro's official GitHub mirror ([libretro-thumbnails](https://github.com/libretro-thumbnails/libretro-thumbnails)), matched by **ROM file name**. Games already in your library are fixed automatically the first time the app starts.
- **Your own covers.** Put an image next to a game with the same name (`River_Raid.a26` + `River_Raid.png`) and it becomes that game's cover. Works offline and for games with no cover in the catalog.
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

## Covers

- Covers need an internet connection on the TV.
- **Consoles:** the cover is looked up by the ROM's file name, so name ROMs after the libretro (No-Intro) catalog, e.g. `Super Mario Bros. (World).nes`. Files with made-up names get no automatic cover.
- **Arcade (FBNeo / MAME):** the cover comes from the game database, so `robocop.zip` gets one as long as the set is recognized.
- **Your own image:** same folder, same name as the game file (for a zipped game, the `.zip` name): `vssmb.zip` + `vssmb.png`. Accepted: `png`, `jpg`, `jpeg`, `webp`. Then hit **Scan (↻)**. Your image always wins over the downloaded cover.

## Build from source

This is upstream Lemuroid plus a small patch ([`lemuroid-plus.patch`](lemuroid-plus.patch)).

- Base: [Swordfish90/Lemuroid](https://github.com/Swordfish90/Lemuroid) at commit `53752bf`
- Apply `lemuroid-plus.patch`, then build the `assembleFreeBundleDebug` variant (JDK 17, Android SDK 35). See Lemuroid's own build docs for the toolchain setup.

## License & credit

The cover fix (GitHub mirror + your own cover images) was written by **[Tor Anders Gustavsen (@toragustavsen)](https://github.com/toragustavsen/lemuroid-plus)** — thank you! It is included here unchanged.

Lemuroid is created by [Filippo Scognamiglio (Swordfish90)](https://github.com/Swordfish90) and licensed under **GPL-3.0**. This is an **unofficial community build**, not affiliated with or endorsed by the original author. It stays under GPL-3.0 — see [LICENSE](LICENSE). The complete corresponding source is the upstream commit above plus `lemuroid-plus.patch`.
