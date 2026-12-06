# Crafty Bay — Flutter Shopping App

Crafty Bay is a Flutter application organized by feature modules. The repository includes separate areas for authentication, product browsing, categories, cart, wishlist, and the home experience, alongside shared application infrastructure.

## Project Modules

- `lib/features/auth/` — authentication data and presentation layers
- `lib/features/home/` — home feature
- `lib/features/products/` — product feature
- `lib/features/category/` — category feature
- `lib/features/cart/` — cart feature
- `lib/features/wishlist/` — wishlist feature
- `lib/features/shared/` — shared feature components
- `lib/app/` — application setup, routing, and theming
- `lib/core/` — shared core utilities
- `lib/l10n/` — localization resources
- `assets/images/` — image assets
- `lib/firebase_options.dart` — generated Firebase platform configuration

## Technology Stack

- Flutter and Dart (the package currently requests Dart SDK `^3.10.1`)
- Provider for state management
- Firebase Core for initialization
- Firebase Analytics and Crashlytics
- HTTP for API requests
- SharedPreferences for local preferences
- Cached Network Image, Flutter SVG, and Carousel Slider
- Flutter localization and intl

## Requirements

Install a Flutter SDK that bundles a compatible Dart SDK (`3.10.1` or newer within the supported Flutter release), then check your setup:

```bash
flutter doctor
```

## Getting Started

```bash
git clone https://github.com/nurul-00/CRAFTY_BAY.git
cd CRAFTY_BAY
flutter pub get
flutter run
```

## Firebase Configuration

The app initializes Firebase and Crashlytics during startup. The repository contains generated platform options in `lib/firebase_options.dart`; make sure they match the Firebase project you intend to use. Configure the required Firebase apps for each target platform and verify Analytics and Crashlytics settings before release.

Never commit Firebase service-account private keys, admin credentials, or other server-side secrets. Review Firestore/database rules and backend authorization before using real customer data.

## Quality Checks

```bash
flutter analyze
flutter test
```

## Scope and Release Readiness

The feature folders show the intended shopping-app areas, but a folder name alone does not prove that every workflow is complete. Verify authentication, product loading, cart updates, wishlist persistence, checkout, and payment behavior in the source before presenting them as finished features. Do not process real payments until a compliant payment provider integration and server-side verification are implemented.

## License

No explicit open-source license is currently specified. Unless a license is added, all rights remain with the repository owner.
