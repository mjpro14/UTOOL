# UTOOL
<img src="https://raw.githubusercontent.com/mjpro14/UTOOL/refs/heads/main/src/main/res/drawable-hdpi/ic_launcher.png" alt="UTOOL provisioning QR code" width="250">


UTOOL is a custom Android Device Policy Controller (DPC) for managing fully managed devices and work profiles. It supports Android 5.0 Lollipop or later.

UTOOL is a modified version of Google's [Test DPC](https://github.com/googlesamples/android-testdpc).
## Download

Get `utool.apk`, `utool-qr.png` and `qr.json` from [Releases](https://github.com/mjpro14/UTOOL/releases).

## Provisioning

> **Note:** QR provisioning may be blocked by Play Protect ("App blocked to protect your device") until Google adds UTOOL to its [DPC allowlist](https://support.google.com/work/android/answer/16694822). You can [request an appeal](https://developers.google.com/android/play-protect/warning-dev-guidance#request-appeal).

### QR code (Device Owner, Android 7.0+)

1. Factory reset the device. **This erases all data.**
2. Tap the welcome screen 6 times.
3. On Android 8.1 or older, connect to the internet if asked, so the device can download a QR reader.
4. Scan this code and follow the instructions:

<img src="https://github.com/mjpro14/UTOOL/releases/download/v2/utool-qr.png" alt="UTOOL provisioning QR code" width="250">

QR code content:

```json
{
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": "com.utool.dpc/com.utool.dpc.DeviceAdminReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "Nn3T4T25TBhUljKLFo7yD5pkrXHa2-4QKQNwV05o2a8",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "https://github.com/mjpro14/UTOOL/releases/download/v2/utool.apk"
}
```

This code installs build `v1`. For a newer build, use the `utool-qr.png` from that release.

### ADB

Install the app first. The device must have no accounts signed in.

```console
adb install utool.apk
```

**Device Owner**

```console
adb shell dpm set-device-owner com.utool.dpc/.DeviceAdminReceiver
```

**Profile Owner, personal device (BYOD)**

1. Open the "Set up UTOOL" app to create a work profile.
2. Skip adding an account at the end.

**Profile Owner, company-owned device (COPE)**

1. Create the work profile as above.
2. Run the command below. `10` is the usual work profile user ID; check yours with `adb shell pm list users`.

```console
adb shell dpm mark-profile-owner-on-organization-owned-device --user 10 com.utool.dpc/.DeviceAdminReceiver
```

**Device Management Role Holder**

```console
adb shell cmd role set-bypassing-role-qualification true
adb shell cmd role add-role-holder android.app.role.DEVICE_POLICY_MANAGEMENT com.utool.dpc
```

This does not persist after a reboot.

## Building

UTOOL uses Bazel 7.4.1.

**GitHub Actions:** add the repository secrets `KEYSTORE_BASE64` and `KEYSTORE_PASSWORD`, then run **Actions → Build UTOOL**. The signed APK and QR code are published to Releases. Never commit the keystore or password.

**Local:** set `ANDROID_HOME` to your Android SDK, make sure `ed` is installed, then run:

```console
bazel build --noenable_bzlmod --enable_workspace //:testdpc
```

A local build is not signed with the UTOOL key, so it will not match the QR checksum.

## License

Apache License 2.0. See [LICENSE](LICENSE). Original work by The Android Open Source Project.
