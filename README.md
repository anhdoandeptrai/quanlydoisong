# quanlydoisong

Personal life-management mobile application built with **Flutter**, **GetX**, **Firebase**, and local **Hive** storage.

> *Personal project.*

## Tech Stack

- **Framework & Language:** Flutter, Dart (`SDK >= 3.4.3`)
- **State Management & Routing:** GetX
- **Backend & Cloud:** Firebase Core, Firebase Auth (with Google Sign-In), Cloud Firestore, Firebase Storage, Firebase Cloud Messaging
- **Local Storage & Utilities:** Hive (`hive_flutter`), Shared Preferences, `flutter_local_notifications`, `intl`, `excel`
- **Charts, Calendar & AI:** `fl_chart`, `syncfusion_flutter_gauges`, `percent_indicator`, `table_calendar`, `google_generative_ai`, `lottie`

## Project Structure

```text
lib/
├── bingdings/       # GetX dependency bindings
├── blockchain/      # Experimental blockchain modules
├── controllers/     # GetX controllers
├── models/          # Data models
├── repository/      # Data access layer
├── services/        # Firebase, notifications, and external services
├── utils/           # Helpers and utilities
├── view/            # UI screens and widgets
├── firebase_options.dart
└── main.dart
```

## Getting Started

```bash
flutter pub get
flutter run
```

> Configure your own Firebase project (`firebase_options.dart` and platform config files) before running against cloud services.