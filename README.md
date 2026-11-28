# İrade (Willpower)

A gamified productivity app that strengthens willpower and self-control. Combines Pomodoro-style focus mechanics with RPG progression, custom goals, and a Token Economy system.

**"Strengthen your willpower, one focus session at a time."** Earn sparks by focusing, complete personal goals, and spend rewards on real-life treats or in-app power-ups.

## Features

- **Focus Engine** — Timed focus sessions (5–60 min) with real-time countdown, interruption detection, and reward calculation
- **Willpower Goals** — Create, complete, and track personal goals with spark/XP rewards
- **Calendar Heatmap** — Monthly view showing goal completion activity
- **Power Shop** — Buy willpower-themed items (Focus Stone, Perseverance Shield, etc.) that boost XP/spark multipliers
- **Custom Rewards** — Create real-life rewards ("Watch an episode", "Coffee break") and redeem with earned sparks
- **Player Progression** — Level up from Beginner to Legend with XP-based advancement
- **Celebrations** — Confetti animation and haptic feedback on session completion
- **Localization** — Turkish (primary) + English

## Tech Stack

| Concern | Choice |
|:---|:---|
| Language | Kotlin 2.1.20 (100% commonMain) |
| UI | Compose Multiplatform 1.10.0 (Material 3) |
| Architecture | MVI + Clean Architecture |
| DI | Koin 4.1.1 |
| Navigation | Decompose 3.4.0 |
| Database | SQLDelight 2.2.1 |
| Async | Kotlin Coroutines 1.10.2 & Flow |

## Platform

- Android (minSdk 24, targetSdk 35)
- iOS (x64, arm64, simulator arm64)

## Project Structure

```
FocusClinic/
├── core/
│   ├── domain/       # Pure Kotlin — entities, value objects, rules, use cases, ports
│   └── data/         # SQLDelight schema and migrations, repositories, drivers
├── composeApp/       # UI, ViewModels, DI, navigation, platform adapters (expect/actual)
│   ├── src/commonMain/
│   ├── src/androidMain/
│   └── src/iosMain/
├── gradle/           # Version catalog (libs.versions.toml) and wrapper
├── build.gradle.kts
└── settings.gradle.kts
```

## Architecture

`settings.gradle.kts` declares three Gradle modules. Dependencies point inwards: the domain module has no project dependencies, the data module implements its ports, and the app module wires both together.

```
:composeApp ──────────────▶ :core:domain
     │                            ▲
     └──────────▶ :core:data ─────┘
```

- **`:core:domain`** — pure Kotlin: entities and value objects, reward/multiplier/streak rules, use cases, and repository ports. Targets JVM and iOS.
- **`:core:data`** — SQLDelight database `FocusClinicDatabase` (schema in `.sq` files, migrations in `1.sqm`), repository implementations and mappers, Android and iOS drivers.
- **`:composeApp`** — Compose Multiplatform UI with MVI state/intent/ViewModels, Koin DI modules (`app/di`), Decompose navigation, and `expect`/`actual` adapters for lifecycle, notifications and haptics.

## Prerequisites

- **JDK 17+** (JDK 23 recommended; JDK 25 is incompatible with Gradle 8.11.1)
- **Android SDK** with compileSdk 35
- **Xcode 15+** (for iOS builds)

## Build & Run

### Android

```bash
# Build debug APK
./gradlew :composeApp:assembleDebug

# Install and run on connected device/emulator
./gradlew :composeApp:installDebug
```

### iOS

Build the shared framework:

```bash
./gradlew :composeApp:linkDebugFrameworkIosSimulatorArm64
```

### Tests

```bash
# Domain unit tests (value objects, rules, use cases)
./gradlew :core:domain:allTests

# Data layer integration tests (SQLDelight repositories)
./gradlew :core:data:testDebugUnitTest

# Presentation layer ViewModel tests
./gradlew :composeApp:allTests
```

## Documentation

- [`ADD.md`](ADD.md) — Architecture Design Document (full specification)
- [`CLAUDE.md`](CLAUDE.md) — Engineering standards and project rules
- [`CHANGELOG.md`](CHANGELOG.md) — Change log
- [`roadmap.md`](roadmap.md) — Project milestones and upcoming work

## License

Released under the MIT License. See [`LICENSE`](LICENSE) for the full text.

Copyright (c) 2026 Ahmet Abdullah Gultekin
