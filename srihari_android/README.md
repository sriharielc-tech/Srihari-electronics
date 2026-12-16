# Srihari Electronics Android App — V2

Android WebView wrapper for the Srihari Electronics TV Service Manager.

## Build APK

GitHub Actions builds a debug APK on each push to `main`, or use Actions → Build Srihari Electronics APK → Run workflow. Download the `SrihariElectronics-APK` artifact and extract `app-debug.apk`.

## V2 improvements
- Tamil-friendly navigation and key TV-service form labels.
- Added TV purchase date field while preserving existing job records.
- Dashboard low-stock alert count.
- Local date handling avoids UTC date shifting.
- Basic phone/amount/stock validation and storage-error feedback.
- WhatsApp and external links open through Android.

## Data safety
Records remain on this device in the app's local WebView storage. There is no cloud sync. Export a JSON backup regularly. Import the JSON backup from the Chrome version using Backup & Settings → Import Backup JSON. The import replaces current app data, so export a backup first.


## V2.1 additions (December 2026)
- Direct Call button on service records (opens the phone dialer using the saved customer number).
- Payment mode saved with each service bill.
- Paid service amount is automatically synchronized as an Income transaction, keyed by Service ID to avoid duplicate entries when editing a job. Outstanding balance is not counted as income until paid.
- Existing service records, inventory, and account entries retain their local storage keys. Export a backup before replacing the installed app as a safety measure.
