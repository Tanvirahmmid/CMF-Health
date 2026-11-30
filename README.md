# CMF-Health — CMF Watch Pro 2 Companion

An open-source, privacy-first Flutter companion app for the **CMF Watch Pro 2**, featuring live BLE health & fitness tracking, 3D MapLibre GPS workouts, 900+ FMC watch faces, notification forwarding, local SQLite backup & restore, and firmware OTA tools.

## Features

- **Health & Activity Dashboard:** Steps, active calories, distance, heart rate, SpO2, sleep stages, stress/mood, water intake, and nutrition/calorie tracking.
- **Workouts & 3D Maps:** Detailed workout history with 3D MapLibre GPS route visualization.
- **Watch Faces:** Browse, preview, build custom dials, and push `.bin` watch faces over BLE.
- **Smartwatch Controls:** Weather sync, music control, alarms, quick-call contacts, wake-on-wrist, DND, 24/7 HR & reminders.
- **Notification Bridge:** Forward selected phone app alerts directly to your watch.
- **Firmware & Diagnostics:** Local OTA firmware flashing, live `0xF5` BLE protocol sync log, and local backup/restore.
- **100% Local & Private:** No accounts, no backend servers, no analytics, and no ads. See [PRIVACY_POLICY.md](./PRIVACY_POLICY.md).

## Getting Started

### Prerequisites
- Flutter SDK (`^3.12.2` Dart SDK)
- Android SDK (API 34+ / Java 17)

### Run Locally
```bash
flutter pub get
flutter run
```

### Run Checks
```bash
flutter analyze
flutter test
```

## Release Signing (Android Certificate)

Release builds read signing credentials from `android/key.properties` (never committed to git). If `android/key.properties` is absent, Gradle falls back to debug signing for local testing.

1. Generate a release keystore:
   ```bash
   keytool -genkey -v -keystore android/app/upload-keystore.jks \
     -keyalg RSA -keysize 2048 -validity 10000 -alias upload
   ```
2. Create `android/key.properties`:
   ```properties
   storePassword=YOUR_STORE_PASSWORD
   keyPassword=YOUR_KEY_PASSWORD
   keyAlias=upload
   storeFile=upload-keystore.jks
   ```
3. Build a signed release APK:
   ```bash
   flutter build apk --release
   ```
4. For GitHub Actions automated releases (`.github/workflows/release.yml`), add repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.

## License & Privacy

- Licensed under the [MIT License](./LICENSE).
- Privacy Policy: [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) (Web: [docs/privacy.html](./docs/privacy.html)).
- Security Policy: [SECURITY.md](./SECURITY.md).
