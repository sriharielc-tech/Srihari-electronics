# Srihari Electronics Android App

Android WebView wrapper for the Srihari Electronics TV Service Manager HTML app.

## Build

GitHub Actions runs on pushes to `main` or manually from Actions > Build Srihari Electronics APK > Run workflow. Download the `SrihariElectronics-APK` artifact and extract `app-debug.apk`.

## Data

The app stores records locally in WebView storage. It does not sync to the cloud. Import the JSON backup created in the existing Chrome app using Backup & Settings > Import Backup JSON. Keep the original backup file safely.
