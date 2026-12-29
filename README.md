<h1 align="center">QuickAPK 4.4.0 Beta</h1>
<p align="center">Build Android APKs and iPhone IPAs from Windows.</p>
<p align="center"><a href="https://github.com/MarwanCodeX21/QuickAPK/raw/refs/heads/main/downloads/QuickAPK-4.4.0-Beta-Windows-x64.zip"><img src="./download.svg" width="318" alt="Download QuickAPK 4.4.0 Beta for Windows x64"></a></p>
<p align="center">Free to use · Developed by <a href="https://github.com/MarwanCodeX21">MarwanCodeX21</a></p>

<p align="center"><img src="./QuickAPK-4.4.0-Preview.png" width="940" alt="QuickAPK showing the unsigned iPhone IPA option for a Flutter ZIP"></p>

## Get started

1. [Download the Windows x64 ZIP](https://github.com/MarwanCodeX21/QuickAPK/raw/refs/heads/main/downloads/QuickAPK-4.4.0-Beta-Windows-x64.zip), extract the whole archive and run **QuickAPK.exe**. The Windows executable is unsigned. Use trusted projects only.
2. Drop a Flutter project ZIP into QuickAPK or select a Swift app. The builder works on a copy.
3. Choose a build format, review the confirmation and click **Build**. Follow progress in the terminal and select **Open Output Folder** when the build finishes.

| Output | Project | Where it builds |
| --- | --- | --- |
| Android APK | Flutter with Android project files | Windows or GitHub Actions |
| iPhone IPA | Flutter with `ios/Runner.xcodeproj` | GitHub Actions on macOS |
| iPhone IPA | SwiftUI source or an xtool-compatible Swift package | Local WSL with Swift, xtool and the iOS SDK, or GitHub Actions on macOS |
| iPhone IPA | Single-app Xcode project ZIP | GitHub Actions on macOS |

**Unsigned IPA** is the default. You can build it without Apple signing credentials. Sign it before installing on an iPhone. For **Signed IPA** cloud builds, configure a distribution certificate, export password and matching provisioning profile under **Settings → Apple signing**. QuickAPK does not publish to the App Store.

**Cloud builds** require GitHub authorization with repository and workflow access. After confirmation, QuickAPK uploads the project to a private branch in your GitHub account’s `QuickAPK-Builds` repository. The branch stays there until you delete it. Remove sensitive files first. GitHub Actions minutes may incur charges.

**Local Android builds** use Flutter, Git, the Android SDK and a compatible JDK. Use **Tool Manager** to check the setup. Smart Cache speeds up repeat builds. You can install an APK on an authorized Android device over USB.

Need Android App Bundles (AAB)? [Version 3.1.2](https://github.com/MarwanCodeX21/QuickAPK/releases/tag/v3.1.2) includes that option.

## Build results

Find your outputs and logs in **Build History** or open `%LOCALAPPDATA%\QuickAPK\Builds` in File Explorer.

<p align="center"><img src="./build-success.webp" width="670" alt="A completed APK build with a debug signing warning and buttons to open the output folder or install on a device"></p>

**Publishing on Google Play?** The example above shows a debug-signed APK for testing. Configure your own release signing in the Flutter project and verify the signing certificate before publishing.

---

© 2026 **MarwanCodeX21** · QuickAPK is free to use and closed source. Third-party notices are included in the Windows download.
