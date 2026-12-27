<h1 align="center">QuickAPK</h1>
<p align="center">Turn a Flutter project ZIP into an Android APK or AAB on Windows.</p>
<p align="center"><a href="https://github.com/MarwanCodeX21/QuickAPK/releases/latest"><img src="./download.svg" width="318" alt="Download QuickAPK for Windows x64"></a></p>
<p align="center">Free to use · Local builds · Developed by <a href="https://github.com/MarwanCodeX21">MarwanCodeX21</a></p>

<p align="center"><img src="./QuickAPK.png" width="940" alt="QuickAPK dashboard with a Flutter ZIP drop area, APK and AAB options, and tool detection"></p>

## Features

- **Drag and drop** a Flutter ZIP or browse for a file. QuickAPK builds from a working copy and leaves the ZIP unchanged.
- **Choose your output** between an Android APK for device testing and an Android App Bundle (AAB) for Google Play.
- **Check your tools** with automatic SDK detection, Java and Gradle compatibility checks, and repair options for supported configurations.
- **Follow the build** in the live terminal, see the current stage and open the full log for diagnostics.
- **Repeat builds faster** with Smart Cache and reopen past output folders from Build History.
- **Install an APK over USB** on a connected Android device after confirmation.

## Requirements

| Component | What you need |
| --- | --- |
| Windows | Windows 10 or 11, 64-bit |
| Flutter | Flutter SDK and Git for Windows |
| Android | Android SDK with the platform and build tools your project needs |
| Java | A JDK compatible with your project's Gradle version |
| Internet | Required for tools and dependencies that haven't been downloaded yet |

## Build your first Android app

1. Open the [latest release](https://github.com/MarwanCodeX21/QuickAPK/releases/latest). Under **Assets**, choose the Windows x64 ZIP. The automatic **Source code** archives contain the files from this page.
2. Extract the ZIP and run **QuickAPK.exe**. Open **Tool Manager** to check Flutter, Java and the Android SDK.
3. Drop in a trusted Flutter project ZIP containing `pubspec.yaml`, `lib/main.dart` and the `android/` folder with its Gradle wrapper.
4. Select **APK** to test on a phone or **AAB** to prepare a Google Play upload. Click **Build** and follow the terminal output.
5. Select **Open Output Folder** to find your file. For APKs, **Install on Device** can install the app on an authorized Android device over USB.

> **Before you build**  
> QuickAPK is an unsigned Windows test release. Flutter and Gradle scripts run on your PC. Only build projects you trust. The first build may need an internet connection to download dependencies.

## Build results

Find your outputs and logs in **Build History** or open `%LOCALAPPDATA%\QuickAPK\Builds` in File Explorer.

<p align="center"><img src="./build-success.webp" width="670" alt="A completed APK build with a debug signing warning and buttons to open the output folder or install on a device"></p>

**Publishing on Google Play?** The example above shows a debug-signed APK for testing. Configure your own release signing in the Flutter project and verify the signing certificate before publishing.

---

© 2026 **MarwanCodeX21** · QuickAPK is free to use and closed source. Third-party notices are included in the Windows download.
