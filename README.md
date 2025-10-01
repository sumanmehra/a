# Video Fixer - Android Project (GitHub-ready)

This repository is ready to be pushed to GitHub. It contains an Android Studio project
and a GitHub Actions workflow that builds a Debug APK automatically.

## How to use (quick)
1. Unzip this folder and open it in Android Studio (or push to GitHub).
2. If using Android Studio: Build -> Build Bundle(s) / APK(s) -> Build APK(s).
3. If using GitHub Actions: push this repo to GitHub (branch `main`) and go to Actions tab.
   The workflow `Build APK` will run and create an artifact `video-fixer-apk` containing the APK.
4. Download the APK and install on your Android device (allow install from unknown sources if required).

## Notes
- Project is minimal and uses a WebView to open local HTML files. Ensure JavaScript enabled in WebView.
- The app will prompt the user to select an HTML file and then load it in the WebView.
