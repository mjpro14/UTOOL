# UTOOL

Modified from Google's Test DPC (https://github.com/googlesamples/android-testdpc),
Apache License 2.0 (see LICENSE). Changes: name, package ID (com.utool.dpc), icon, build workflow.

## Build (GitHub, repository must be PUBLIC so phones can download the APK)
1. Put these files in your repository, including the hidden `.github` folder.
2. Settings > Secrets and variables > Actions > New repository secret:
   - `KEYSTORE_BASE64`: contents of utool-keystore-base64.txt
   - `KEYSTORE_PASSWORD`: contents of utool-keystore-password.txt
3. Actions > Build UTOOL > Run workflow.
4. Open Releases: utool.apk, utool-qr.png, qr.json.

Never commit the keystore or password. Keep a backup: losing them means you cannot update UTOOL.

## Provision
Factory reset the phone, tap the welcome screen 6 times, scan utool-qr.png.
Play Protect may block the app until Google has allowlisted it:
https://developers.google.com/android/play-protect/warning-dev-guidance#request-appeal
