# Crafty Bay — Flutter

A Flutter shopping application project with feature-oriented folders, localization support, Firebase services, and a reusable UI structure.

## Technology
- Flutter and Dart
- Provider
- Firebase Core, Analytics, and Crashlytics
- HTTP
- SharedPreferences
- Cached Network Image
- Flutter localization and intl
- Carousel Slider and Flutter SVG

## Project Structure
- `lib/app/` — application setup
- `lib/core/` — shared core functionality
- `lib/features/` — feature modules
- `lib/l10n/` — localization resources
- `assets/images/` — image assets
- `lib/firebase_options.dart` — generated Firebase platform configuration

## Getting Started
```bash
git clone https://github.com/nurul-00/CRAFTY_BAY.git
cd CRAFTY_BAY
flutter pub get
flutter run
```

## Firebase and Environment Setup
Configure Firebase for each platform using the official FlutterFire setup process. Review generated configuration files before publishing and never commit service-account private keys or other server secrets.

## Quality Checks
```bash
flutter analyze
flutter test
```

## Status
The package dependencies and source layout indicate an e-commerce-style app. Confirm implemented catalog, cart, checkout, and payment workflows from the feature code before treating them as production functionality. No license is currently specified.
