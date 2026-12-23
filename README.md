# Lightning

Lightning is a Flutter sync client for Mammatus Cloud. It connects to a
Mammatus server and synchronizes a selected folder with the user's account.

## Status

Lightning is an early-stage client. A Linux package has been smoke-tested for
startup, but login and sync have not been verified end-to-end against a Mammatus
server. Keep backups of your files before using sync.

The client supports manual sync, optional five-minute automatic sync, and
per-path sync and compression rules. Deletions are not propagated, and
zero-byte local files are not currently uploaded.

## Download a candidate

Download the latest prerelease from
[GitHub Releases](https://github.com/zodiac1913/lightning/releases). No Flutter
installation is needed to run a downloaded package.

- **Windows:** Download `lightning-windows.zip`, extract it, and run
  `lightning.exe` from the extracted folder.
- **Linux:** Download `lightning-linux.tar.gz` and
  `lightning-linux-install.sh` to the same folder, then run
  `bash lightning-linux-install.sh`.
- **macOS:** Download `lightning-macos.zip` and extract the app. It is not
  notarized by Apple, so macOS may warn or block it.
- **Android:** Install `lightning.apk`. It is signed with a debug key that can
  change between builds; an update may require uninstalling the previous app
  and could remove its app data.
- **iOS:** `lightning-ios-unsigned.ipa` is an experimental unsigned build. It
  must be signed with a suitable certificate and provisioning profile before
  installation. iOS sync has not been tested on a device.

## Run from source

Install the Flutter SDK and the platform-specific development tools described
in the [Flutter documentation](https://docs.flutter.dev/get-started/install).
The Dart SDK version must satisfy the constraint in `pubspec.yaml`.

```sh
flutter pub get
flutter run
```

Enter your Mammatus server URL and account credentials, then choose a local
folder and select **Sync Now**. On Android, the app uses
`Documents/Mammatus` instead of a folder picker. On iOS, it uses the app's
`Mammatus` folder, available in the Files app. The server must be reachable
from the device. Automatic sync runs every five minutes while the app is open.
On macOS, if a saved folder is no longer accessible after restarting the app,
choose it again to grant access.

## Build packages

Build on the target platform with Flutter and its platform prerequisites:

```sh
# Linux
./tool/build_linux.sh

# Android
flutter build apk --release
```

On Windows, run `powershell -ExecutionPolicy Bypass -File tool/build_windows.ps1`.
The desktop scripts place packages in `build/dist/`. The Android APK is under
`build/app/outputs/flutter-apk/`.

## Releases

Push a tag in `YYYY.MM.DD.xx` format, such as `2026.12.23.00`, to build and
publish a GitHub prerelease. Use a new two-digit sequence (`00` through `99`)
for each release on the same date. GitHub Actions builds Windows, Linux,
macOS, Android, and an unsigned iOS IPA on the appropriate hosted runners.
The release is published after the Windows, Linux, and Android builds succeed;
macOS and iOS candidates are added when their builds succeed.

The tag is the canonical release version. Platform version metadata uses
`YYYY.M.D` as the build name; Windows and macOS use the daily sequence as the
build number, while Android and iOS use `YYYYMMDDxx`. Android also uses the
full tag as its version name.

The Android release configuration currently uses the debug signing key.
Configure a private release signing key before distributing production builds.
Updates to existing Android installations must use the same signing key; do not
commit the key or its passwords. Publishing a release does not automatically
enable Mammatus download links, which currently display "Coming Soon".

## License

[MIT](LICENSE)
