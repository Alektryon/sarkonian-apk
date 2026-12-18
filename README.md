# Sarkonian Mesh-Tag Calculator (Android)

Android version of the **Sarkonian Mesh-Tag Calculator**, a tool that calculates Sarkonian mesh-tags from any selection of Zones, following the CCRU Pandemonium system and the Numogram. Works fully offline.

## Download

**[⬇ Download the latest APK](https://github.com/Alektryon/sarkonian-apk/releases/latest)**

### Installing on your phone

1. Open the link above on your Android phone and download `Sarkonian-Mesh-Tag-Calculator-v1.1.apk`.
2. Open the downloaded file. Android will ask you to allow installing apps from your browser or file manager. Allow it once.
3. If Google Play Protect shows a warning, tap **More details → Install anyway**. This is normal for apps distributed outside the Play Store.

Requires Android 8.0 or later.

## What it does

Select any combination of the ten Zones (9–0) and the app instantly returns:

- **Always:** the Sarkonian mesh-tag (e.g. `0137`), its order-number (`#138`) and the 10-bit binary code (`0010001010`, Zones ordered `9876543210`).
- **1 Zone:** the Zone's description, Region, Pylon and quasiphonic particle.
- **2 Zones:** the Demon's net-span, mesh-number (`#00`–`#44`), name, title and description, plus its Door when the net-span contains Zone-0.
- **3 or more Zones:** the Impulse-Entity's net-span, in descending order (e.g. `7:3:1`).

With no Zone selected, the mesh-tag is *unassigned* (`#0`, `0000000000`).

## Project structure

The app is a lightweight WebView that displays a single HTML page, with its fonts bundled so it needs no internet connection.

```
app/src/main/assets/index.html     ← the calculator itself (edit this)
app/src/main/assets/fonts/         ← VT323 and Share Tech Mono
app/src/main/java/.../MainActivity.java
.github/workflows/android.yml      ← automatic build and release
```

To change the app, edit only `app/src/main/assets/index.html`.

## Building

- **Automatically (GitHub Actions):** every push to the main branch builds the APK and attaches it to the release. To publish a new version, raise `versionName` (and `versionCode`) in `app/build.gradle` before pushing.
- **Android Studio:** File → Open this folder → Build → Build APK(s).
- **Command line:** `gradle assembleDebug` (JDK 17, Gradle 8.7+, Android SDK 34). The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Related

- Web version: [Alektryon/sarkonian](https://github.com/Alektryon/sarkonian)

## Credits

Based on the Numogram and Pandemonium Matrix of the CCRU (Cybernetic Culture Research Unit).

Vibe coded with [Claude](https://claude.ai).
