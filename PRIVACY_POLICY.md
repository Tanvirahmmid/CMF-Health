# Privacy Policy — CMF Watch Pro (CMF-Health)

**Effective Date:** November 30, 2026  
**Developer:** Tanvirahmmid  
**Repository:** [Tanvirahmmid/cmf-app](https://github.com/Tanvirahmmid/cmf-app)

CMF Watch Pro ("the App") is an open-source companion application for the CMF Watch Pro 2. Your privacy is a core principle of this project: **the App has no backend servers, no user accounts, no analytics, and no advertising SDKs.**

---

## 1. Data Stored Locally on Your Device

All personal, health, and configuration data is stored exclusively in a local SQLite database on your device:

- **Body Profile & Daily Goals:** Height, weight, age, step/distance/calorie targets.
- **Health & Fitness Metrics:** Steps, heart rate, SpO2, sleep stages, stress/mood logs, water intake, nutrition/calorie logs, and workout summaries synced from your watch over Bluetooth Low Energy (BLE).
- **Workout GPS Routes:** Location coordinates recorded during outdoor workouts for 3D MapLibre visualization.
- **App Settings & Watch Preferences:** Alarms, watch contacts, notification app filters, and weather city preferences.

You can export or delete your local data at any time using the **Backup & Restore** or **Clear Cache / Reset** tools inside **Settings**.

---

## 2. Permissions & Why They Are Requested

| Permission | Purpose |
| :--- | :--- |
| **Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH`)** | Discover, pair, and communicate with your CMF Watch Pro 2 over BLE (health sync, watch faces, firmware OTA, alarms, weather, and music control). |
| **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)** | Required by Android for BLE scanning on Android 11 and below, for recording GPS workout routes, and for fetching local weather. |
| **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`) & `QUERY_ALL_PACKAGES`** | Lets you choose which installed phone apps forward notifications to your watch. Notification text is sent directly to your watch over BLE and is never uploaded or logged externally. |
| **Contacts (`READ_CONTACTS`)** | Optional; used only when you pick a phone contact to sync to your watch's quick-call contacts list. |
| **Foreground Service & Notifications (`FOREGROUND_SERVICE_CONNECTED_DEVICE`, `POST_NOTIFICATIONS`, `WAKE_LOCK`)** | Keeps the BLE connection alive reliably in the background so notifications, weather updates, and health sync continue working. |
| **Internet (`INTERNET`)** | Used only for user-initiated or configured features: fetching weather forecasts, browsing/downloading community watch faces, and loading MapLibre map tiles. |

---

## 3. Third-Party Services

The App does not send your health data, contacts, or notifications to any third party. Network requests occur only for:
- **Weather data** (fetching forecast for your selected city/coordinates).
- **MapLibre map tiles** (rendering workout route maps).
- **Watch Face Market** (downloading `.bin` watch face assets when you browse or install them).

---

## 4. Data Sharing & Security

- **Zero Telemetry:** No crash reporters, ad trackers, or usage analytics are included.
- **User-Controlled Backups:** If you export a backup file, it is saved to your chosen local location; you are responsible for securing exported backup files.

---

## 5. Contact

If you have questions or privacy concerns, please open an issue on the [GitHub Repository](https://github.com/Tanvirahmmid/cmf-app/issues).
