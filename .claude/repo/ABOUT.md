# About: blog-mobile-android-kotlin

## Purpose
Native Kotlin/Jetpack Compose Android application for the authenticated blog platform.

## Key Responsibilities
- Android authentication (Google Sign-In, Email+OTP)
- Blog reading with offline support via Room
- Push notifications via Firebase Cloud Messaging
- Material Design 3 UI

## Related Repos
- `blog-docs` — Architecture, ADRs, API spec
- `blog-api-strapi` — Backend API consumed by this app
- `blog-infra-azure` — Firebase and notification infrastructure

## Key Files
- `app/src/main/java/.../presentation/` — Compose UI + ViewModels
- `app/src/main/java/.../domain/` — Use cases and entities
- `app/src/main/java/.../data/` — Retrofit API + Room
- `.github/workflows/` — CI pipeline

## Relevant ADRs
- ADR-002: JWT Authentication strategy
- ADR-003: Provider integration (Google Sign-In)
