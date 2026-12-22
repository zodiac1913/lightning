# Lightning

Lightning is a Flutter sync client for Mammatus Cloud. It connects to a
Mammatus server and synchronizes a selected folder with the user's account.

## Run from source

Install the Flutter SDK and the platform-specific development tools described
in the [Flutter documentation](https://docs.flutter.dev/get-started/install).
The Dart SDK version must satisfy the constraint in `pubspec.yaml`.

```sh
flutter pub get
flutter run
```

Enter your Mammatus server URL and account credentials, then select a local
folder to sync. The server must be reachable from the device.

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

The current Android release configuration uses the debug signing key. Configure
a private release signing key before distributing an APK. Updates to existing
Android installations must use the same signing key as the installed app; do
not commit the key or its passwords.

Mammatus currently serves Lightning packages from its `web/public` directory.
Building this repository does not automatically publish a release or update
those downloads.
