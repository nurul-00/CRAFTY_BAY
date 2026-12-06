# Crafty Bay — Flutter Shopping Application

<p align="center">
  <strong>A feature-organized Flutter shopping app project</strong><br/>
  Built with Flutter, Dart, Provider, and Firebase services.
</p>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Goals](#project-goals)
- [Technology Stack](#technology-stack)
- [Application Organization](#application-organization)
- [Feature Modules](#feature-modules)
- [Application Infrastructure](#application-infrastructure)
- [Getting Started](#getting-started)
- [Firebase Configuration](#firebase-configuration)
- [Localization](#localization)
- [Development Workflow](#development-workflow)
- [Quality Checks](#quality-checks)
- [Security and Release Considerations](#security-and-release-considerations)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Potential Improvements](#potential-improvements)
- [License](#license)

## Project Overview

**Crafty Bay** is a Flutter shopping application repository structured around independent feature areas. Instead of placing every screen and supporting class in one large directory, the codebase separates shopping-related modules such as authentication, products, categories, cart, wishlist, and the home experience.

The project also includes shared application infrastructure for routing, theming, core utilities, localization, and Firebase initialization. This organization provides a foundation for developing and maintaining a multi-screen shopping application.

> **Project status:** This README documents the repository structure and declared dependencies. A module being present in the source tree does not, by itself, confirm that its complete end-to-end shopping workflow is production-ready.

## Project Goals

The repository is organized to support the following development goals:

- Keep related UI, data, and supporting code close to the feature they belong to.
- Separate shared application infrastructure from individual shopping features.
- Use Provider for application state management.
- Integrate Firebase services for application initialization, analytics, and crash reporting.
- Keep the project extensible as additional shopping workflows are implemented.
- Maintain localization resources separately from feature implementation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application UI and runtime |
| Dart | Main programming language |
| Provider | State management dependency |
| Firebase Core | Firebase initialization |
| Firebase Analytics | Application usage analytics integration |
| Firebase Crashlytics | Crash reporting integration |
| HTTP | Network requests |
| Shared Preferences | Local key-value preferences |
| Cached Network Image | Network image loading and caching |
| Flutter SVG | SVG asset rendering |
| Carousel Slider | Carousel-style UI components |
| Flutter Localization / intl | Localization and internationalized text support |

The package currently requests Dart SDK `^3.10.1`. Use a Flutter SDK that includes a compatible Dart version.

## Application Organization

The source tree is organized by feature, with shared application-level code kept separately.

```text
lib/
├── app/                 # Application setup, routing, and theming
├── core/                # Shared utilities and common infrastructure
├── features/
│   ├── auth/            # Authentication feature
│   ├── home/            # Home experience
│   ├── products/        # Product-related feature
│   ├── category/        # Product category feature
│   ├── cart/            # Shopping cart feature
│   ├── wishlist/        # Wishlist feature
│   └── shared/          # Shared feature components
├── l10n/                # Localization resources
└── firebase_options.dart # Generated Firebase platform options

assets/
└── images/              # Application image assets

test/                    # Flutter tests
pubspec.yaml              # Dependencies and project configuration
l10n.yaml                 # Localization generation configuration
```

### Why feature-oriented organization?

A feature-oriented structure helps developers locate related code without navigating a single oversized screens directory. It can also make future refactoring easier: a feature can be improved with less impact on unrelated parts of the application.

The `app/` and `core/` directories are intended for application-wide concerns, while `features/` groups functionality by the user-facing area it supports.

## Feature Modules

The repository contains the following feature areas:

### Authentication — `features/auth/`

The authentication module is the dedicated location for authentication-related data and presentation code. Keep sign-in, registration, session handling, and authentication-specific UI changes within this feature as those workflows are implemented and verified.

### Home — `features/home/`

The home module contains the home experience. It is the natural place for the main shopping entry point and for coordinating navigation to other shopping areas.

### Products — `features/products/`

The products module groups product-related functionality. Product listing, product details, and related data handling belong in this area when implemented.

### Categories — `features/category/`

The category module provides a separate location for category-related UI and logic, keeping category navigation distinct from product details and cart operations.

### Cart — `features/cart/`

The cart module is reserved for shopping-cart functionality. Before describing checkout as complete, verify that cart state, quantity changes, totals, and order submission are all implemented and tested.

### Wishlist — `features/wishlist/`

The wishlist module keeps saved-product functionality separate from the cart. Verify persistence and account synchronization behavior before promising that saved items follow a user across devices.

### Shared feature components — `features/shared/`

Components that are genuinely reused across multiple feature areas can be placed here. Avoid moving feature-specific business logic into shared folders merely to reduce file count.

## Application Infrastructure

### State management

Provider is included as the state-management dependency. It can expose state to widgets and coordinate UI updates. Keep state ownership clear and avoid placing unrelated feature state in a single global provider.

### Firebase

Firebase Core, Analytics, and Crashlytics are declared dependencies. The repository includes generated platform configuration in `lib/firebase_options.dart`.

Firebase configuration must match the Firebase project and target platforms used by the developer. Analytics and Crashlytics should be checked in the Firebase console before release.

### Networking and images

The project declares HTTP for network requests and Cached Network Image for loading remote images. Flutter SVG and Carousel Slider are also included for UI presentation.

## Getting Started

### Prerequisites

Install the following tools:

- Flutter SDK with Dart SDK compatible with `^3.10.1`
- Git
- Android Studio, VS Code, or another Flutter-compatible IDE
- An Android emulator, iOS simulator, or supported physical device
- Internet access for dependency installation and any remote services used by the app

Check your Flutter installation:

```bash
flutter doctor
```

### Clone the repository

```bash
git clone https://github.com/nurul-00/CRAFTY_BAY.git
cd CRAFTY_BAY
```

### Install dependencies

```bash
flutter pub get
```

### Run the application

```bash
flutter run
```

If more than one device is connected, list available targets and select one:

```bash
flutter devices
flutter run -d <device-id>
```

## Firebase Configuration

Before running the project against your own Firebase environment:

1. Create or select a Firebase project.
2. Register the required Android, iOS, web, or desktop application targets.
3. Generate or refresh FlutterFire platform configuration for the selected Firebase project.
4. Confirm that `lib/firebase_options.dart` matches the intended project.
5. Enable only the Firebase products the application actually uses.
6. Review Analytics and Crashlytics settings for the target platform.
7. Configure database access rules and any server-side authorization independently of the client application.

Do not commit Firebase service-account private keys, admin credentials, private certificates, or other server-side secrets. A client configuration file is not a replacement for secure backend authorization.

## Localization

The repository includes a `lib/l10n/` directory and an `l10n.yaml` configuration file. Keep translated resources consistent across supported locales.

When adding a new user-facing string:

- Add the string to the localization source rather than hard-coding it in a widget.
- Keep translations semantically consistent.
- Regenerate localization output using the project's configured Flutter localization workflow.
- Verify layouts with longer translated text.

## Development Workflow

A recommended workflow for contributing changes:

1. Identify the feature that owns the behavior.
2. Keep presentation and state changes within that feature where practical.
3. Reuse shared components only when multiple features genuinely need them.
4. Add or update tests for changed behavior.
5. Run static analysis and tests before committing.
6. Review Firebase rules, network behavior, and error handling before release.

## Quality Checks

Run static analysis:

```bash
flutter analyze
```

Run the test suite:

```bash
flutter test
```

Build an Android release package:

```bash
flutter build apk --release
```

These commands are recommended validation steps. Their presence here does not imply that every platform build has been executed successfully for every change.

## Security and Release Considerations

A shopping application can process account information and potentially sensitive customer activity. Before using real users or transactions:

- Enforce authorization on the backend; do not rely on hidden client-side buttons or routes.
- Review Firestore or other database security rules.
- Validate all user input on both client and server.
- Do not store payment secrets or privileged credentials in the Flutter application.
- Use a trusted payment provider and verify payment results on a secure backend.
- Avoid logging personal information, authentication tokens, or payment details.
- Confirm that Crashlytics and Analytics collection follows the application's privacy requirements.
- Test failure states such as no network, expired sessions, empty product results, and rejected requests.

Do not process real payments until a compliant payment integration and server-side payment verification are in place.

## Current Scope and Limitations

The repository provides a feature-oriented Flutter structure and declares the dependencies described above. The following should be verified in the implementation before being advertised as complete:

- End-to-end registration, login, logout, and session restoration.
- Product retrieval, pagination, and product detail behavior.
- Category filtering and navigation.
- Cart quantity updates, price calculation, and persistence.
- Wishlist add/remove behavior and synchronization.
- Checkout, order creation, and payment verification.
- Loading, empty, offline, and error states.
- Automated tests for important business rules.

## Potential Improvements

A practical next development sequence could be:

1. Document the actual API contract and data models used by each feature.
2. Add unit tests for state-management and business logic.
3. Add widget tests for authentication, product, cart, and wishlist flows.
4. Introduce consistent loading, empty, and error-state components.
5. Add integration tests for the highest-value user journeys.
6. Add CI checks for formatting, analysis, and tests.
7. Review accessibility, localization, and responsive layouts.
8. Complete security and release-readiness reviews before publishing.

## License

No explicit open-source license is currently specified in this repository. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reusing or redistributing the project.
