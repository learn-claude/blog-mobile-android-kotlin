# blog-mobile-android-kotlin

Kotlin Android app for the **Authenticated Blog Platform**.

## Overview

Native Android application built with Kotlin and Jetpack Compose providing:
- Authentication (Google Sign-In, Email+OTP)
- Blog reading experience (listing, detail, offline cache)
- Push notifications via Firebase Cloud Messaging
- Material Design 3 UI

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin 1.9 |
| UI | Jetpack Compose |
| Min SDK | API 26 (Android 8.0) |
| Auth | Google Identity, Firebase Auth |
| Networking | Retrofit 2 + OkHttp |
| DI | Hilt |
| Storage | Room |
| Testing | JUnit 5 + Espresso |

## Prerequisites

- Android Studio Hedgehog (2023.1.1)+
- JDK 17
- Android SDK API 34

## Installation

```bash
git clone https://github.com/learn-claude/blog-mobile-android-kotlin.git
cd blog-mobile-android-kotlin
```

Open in Android Studio. Add `google-services.json` to `app/`.

## Development

```bash
./gradlew build          # Build
./gradlew test           # Unit tests
./gradlew connectedTest  # Instrumented tests
./gradlew lint           # Lint
```

## Architecture

Clean Architecture + MVVM:
- `presentation/` — Compose UI + ViewModels
- `domain/` — Use cases, entities, repository interfaces
- `data/` — Repository implementations, API, Room

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT
