<div align="center">

<img src="assets/logo.png" alt="Vehicle Cost Tracker Logo" width="96" />

# Vehicle Cost Tracker

**A dark-themed Flutter app for tracking fuel expenses, service history, and maintenance schedules across all your vehicles — offline and in 5 languages.**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%5E3.9.2-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

<br />

<img src="docs/showcase.jpg" alt="Vehicle Cost Tracker App Showcase — Home, Refueling Log, and Maintenance Reminders" width="100%" />

</div>

---

## Features

### Core Tracking
- **Multi-Vehicle Garage** — Add, view, edit, and delete vehicles with make, model, year, odometer reading, color, license plate, engine type, and optional chassis number. Includes built-in brand logos for Audi, BMW, Citroën, Ford, Mercedes-Benz, Opel, Peugeot, Renault, Škoda, and Volkswagen.
- **Refueling Log** — Log fuel quantity and price per unit with automatic total cost calculation. Browse monthly history with a 2×2 statistics summary (monthly cost, all-time total, average per fill, and monthly fuel volume).
- **Service Log** — Record repairs and maintenance across 13 service types (oil change, air/pollen/fuel filters, spark plugs, front & rear brake pads, brake fluid, coolant, clutch, timing/control belt, technical exam, or custom unique services) with a unified chronological feed of services and refuels.
- **Maintenance Reminders** — Tracks both **distance-based** and **time-based** service intervals with urgency progress bars and clear visual status indicators:
  - **Overdue** (`≥ 100%`)
  - **Upcoming** (`≥ 80%`)
  - **Pending / OK** (`< 80%`)

### Customization & Localization
- **5 Languages** — English (`en`), Hungarian (`hu`), German (`de`), Serbian (`sr`), and Russian (`ru`) via Flutter `gen-l10n` (`.arb` files).
- **Currencies** — `USD ($)`, `EUR (€)`, `HUF (Ft)`, `GBP (£)`, `RSD (din)`, and `RUB (₽)`.
- **Units** — Switch between kilometers (`km`) / miles (`mi`) and liters (`L`) / gallons (`gal`).
- **Quick Presets** — One-tap regional configuration presets for Hungary, USA, Germany, UK, Serbia, and Russia.
- **Offline-First & Dark Mode** — Material 3 dark theme with all vehicle data persisted locally as JSON via `path_provider` — no account or internet connection required.

---

## Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (compatible with Dart SDK `^3.9.2`)
- Android Studio / Xcode (for running on an emulator, simulator, or physical device)

### Installation

```bash
git clone https://github.com/D0M1N1Kx/Vehicle-Cost-Tracker.git
cd Vehicle-Cost-Tracker
flutter pub get
flutter gen-l10n
flutter run
```

### Build for Release

```bash
# Android APK
flutter build apk --release

# iOS
flutter build ios --release
```

### Run Tests

```bash
flutter test
```

---

## Architecture

The project follows the **MVVM (Model–View–ViewModel)** pattern paired with **Provider** for state management and a lightweight **Repository** layer for local JSON file persistence (`datas.json` via `path_provider`).

```text
Page / Widget (View)  ──►  ViewModel (ChangeNotifier / Provider)  ──►  Repository  ──►  Local JSON Storage
```

### Tech Stack
| Layer | Technology |
| :--- | :--- |
| Framework | Flutter (Material Design 3, Dark Theme) |
| Language | Dart `^3.9.2` |
| State Management | `provider` `^6.1.5+1` |
| Local Storage | `path_provider` `^2.1.5` (JSON files) |
| Localization | `flutter_localizations` & `intl` `^0.20.2` |
| App Icons | `flutter_launcher_icons` `^0.14.4` |

### Project Structure

```text
lib/
├── main.dart                     # App entry point, Material 3 theme & localization setup
├── l10n/                         # ARB translation files & generated AppLocalizations
│   ├── app_en.arb
│   ├── app_hu.arb
│   ├── app_de.arb
│   ├── app_sr.arb
│   └── app_ru.arb
├── models/                       # Data models with JSON serialization
│   ├── vehicle.dart
│   ├── refuel.dart
│   ├── service.dart
│   ├── service_type.dart
│   ├── maintenance_reminder.dart
│   ├── settings.dart
│   └── field_type.dart
├── services/                     # Local file persistence (Repository pattern)
│   ├── vehicle_repository.dart
│   └── settings_repository.dart
├── viewmodels/                   # ChangeNotifier ViewModels
│   ├── garage_view_model.dart
│   ├── refueling_view_model.dart
│   ├── service_view_model.dart
│   ├── maintenance_reminder_view_model.dart
│   └── settings_view_model.dart
├── pages/                        # App screens
│   ├── main_page.dart
│   ├── garage_page.dart
│   ├── vehicle_detail_page.dart
│   ├── add_vehicle_page.dart
│   ├── edit_vehicle_page.dart
│   ├── refueling_log_page.dart
│   ├── service_log_page.dart
│   ├── maintenance_reminder_page.dart
│   └── settings_page.dart
└── widgets/                      # Reusable UI components
    ├── button_card.dart
    ├── custom_input_field.dart
    ├── empty_garage.dart
    ├── month_selector.dart
    ├── service_list_tile.dart
    ├── vehicle_list.dart
    ├── add_service_dialog.dart
    └── vehicle_selector_dialog.dart
```

---

## Usage Overview

1. **Add a Vehicle** — Open **Garage**, tap **+**, and enter your vehicle's details.
2. **Log Refuels** — Open **Refueling Log**, enter fuel quantity and unit price, and save. Monthly statistics update automatically.
3. **Track Services** — Open **Service Log**, tap **+ New service log**, pick a service type, enter the cost and odometer reading, and review the combined service & refuel timeline.
4. **Check Reminders** — Open **Maintenance reminder** to see overdue, upcoming, and pending maintenance tasks with progress bars.
5. **Configure Preferences** — Open **Settings** to change language, currency, units, or apply a country preset in one tap.

---

## Roadmap

- [ ] Export / import vehicle data (CSV, PDF)
- [ ] Charts and richer cost analytics
- [ ] Local push notifications for upcoming maintenance
- [ ] Receipt photo attachments
- [ ] Light / dark theme toggle
- [ ] Custom user-defined service types
- [ ] Optional cloud backup & sync

---

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is open source and licensed under the [MIT License](LICENSE).

Created by [D0M1N1Kx](https://github.com/D0M1N1Kx).
