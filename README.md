<div align="center">

# FloraCo · Flutter Test Project

A three-step onboarding flow built with Flutter and BLoC.

**Flutter · Dart · flutter_bloc · Google Fonts**

</div>

![Goal selection, birth-year picker, and selection summary](docs/images/app-preview.png)

## About the Project

FloraCo is a small Flutter test project demonstrating how to manage a multi-step interface with BLoC. The user chooses a goal, selects a birth year, and sees both values on a summary screen.

The implementation focuses on event-driven state updates, shared BLoC providers, named routes, and reusable interface components. The visual design uses pastel backgrounds, Nunito typography, and image assets for the arrows and Next button.

## User Flow

| Step | Interaction |
| --- | --- |
| Choose a goal | Select **Track my period** or **Get pregnant** |
| Select a birth year | Scroll a wheel picker and tap **Next** |
| Review the result | View the goal and year selected in the previous steps |

The year picker contains **35 years, from 1980 through 2014**, and starts at 1980. Despite the screen heading “Log in your date of birth,” the input collects only a year.

The project implements this onboarding demonstration; it does not include cycle tracking, predictions, or reproductive health calculations.

## State Management

Three BLoCs are registered above the application through `MultiBlocProvider`:

| BLoC | Responsibility |
| --- | --- |
| `FirstScreenBloc` | Stores the selected goal in a `FirstScreenModel` |
| `SecondScreenBloc` | Stores the selected year in a `SecondScreenModel` |
| `RouteBloc` | Emits the screen selection used to navigate between steps |

A goal tap dispatches a selection event and a route event. Tapping **Next** stores the year and requests the summary screen. The summary reads both values through `BlocBuilder`.

## Getting Started

The declared Dart SDK range is **`>=3.1.0 <4.0.0`**. Use a Flutter SDK bundled with a compatible Dart version.

```shell
git clone https://github.com/rulkav/flora_co.git
cd flora_co
flutter pub get
flutter run
```

Connect a device or start an emulator before running the app. No API keys, Firebase setup, or backend configuration are required by the application code.

The repository includes Android, iOS, Web, and desktop platform scaffolding. Runtime compatibility across these targets has not been verified.

## Project Structure

```text
assets/
├── icons/                         # Right-arrow image
└── images/                        # Pastel backgrounds and Next button
lib/
├── main.dart                      # Entry point and global providers
├── application.dart               # MaterialApp and named routes
├── common/
│   ├── assets.dart                # Asset path constants
│   ├── bloc/route/                # Screen navigation events and states
│   ├── enums/                     # Screen identifiers
│   └── widgets/                   # Background, button, and provider widgets
└── features/
    ├── main_screen/               # Route-state listener
    ├── first_screen/              # Goal selection UI, model, and BLoC
    ├── second_screen/             # Year picker UI, model, and BLoC
    └── third_scereen/             # Summary screen
```

The package name in `pubspec.yaml` is `test_flora_co`. The `third_scereen` folder name reflects the spelling in the original source.

## Implementation Notes

- Selections remain in memory and reset when the app restarts.
- The year range is fixed in the source rather than derived from the current year.
- The shared background widget blocks system back navigation.
- Route transitions emit a loading state followed by a screen state. The route listener currently pushes on every emitted state, so duplicate route entries can occur.
- Fixed spacing and text sizes need checking on smaller screens.
- The repository does not include a `test/` directory.

This README is based on source inspection. The application has not been built or run as part of this documentation update.
