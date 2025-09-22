# Contact Messenger - Flutter Prototype (UI mockup)

This ZIP contains the **source code** for the Flutter UI mockup.

## Build APK locally

1. Install Flutter SDK: https://flutter.dev/docs/get-started/install
2. Ensure Android SDK + emulator/device is set up.
3. Run in terminal:
   ```bash
   flutter pub get
   flutter build apk --release
   ```
4. Find your APK at `build/app/outputs/flutter-apk/app-release.apk`.

## GitHub Actions (Automatic APK builds)

This project includes a GitHub Actions workflow in `.github/workflows/flutter-apk.yml`.

Steps:
1. Push this project to a GitHub repo.
2. Go to the **Actions** tab in GitHub and enable workflows.
3. On every push to `main`, GitHub will build your APK automatically.
4. After the build, download the APK from the workflow **Artifacts**.

