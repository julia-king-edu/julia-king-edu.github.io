---
layout: single
title: "Logbook"
permalink: /logbook/
author_profile: true
redirect_from:
  - /loogbook
  - /loogbook/
---

**Logbook** is a local-first, privacy-focused **Dialectical Behavior Therapy (DBT)** companion app built with Flutter. It digitizes paper DBT worksheets—such as the *Wochenprotokoll* and *Spannungskurve*—into a fast daily habit that stays usable during high distress, while exporting familiar weekly matrix and tension-curve PDF reports for therapy.

[View source on GitHub →](https://github.com/julia-king-edu/logbook-dbt){: .btn .btn--primary}

## What it does

- **Daily Goals (*Tagesziel*)** — Plan daily goals in a 7-day view, evaluate them at the end of the day in the Daily Protocol, and include them in the weekly PDF report.
- **24-Hour Tension Curve (*Spannungskurve*)** — Tap to plot or delete hourly points with smooth interpolation, optional numbered dots (`1–10`), and a configurable day cycle (e.g., `04:00 → 04:00`) that matches your actual sleep schedule. High-tension points (`≥ 7`) are color-coded by status: unanalyzed, analyzed high tension, or dissociation.
- **Daily Protocol (*Wochenprotokoll*)** — Card-based daily log with collapsible, progress-badged sections and auto-save. Tracks pleasant and difficult events, self-efficacy moments, distress, self-compassion, suicidal ideation, dissociation, sleep quality, therapy trust, *Neue Wege*, problem behaviors (urge and action), applied skills, hydration (mL), and weekly highlights. Sections and custom items can be reordered or archived.
- **Weekly Review & Vector PDF Export** — Customizable review modules including a 7-day *Wochenprotokoll* matrix, hourly tension pattern comparison, weekly completeness, crisis analyses summary, dissociation diary, 28-day skills and behavior breakdown, and days since last problem behavior. Exports a multi-page **A4 landscape vector PDF** containing the weekly matrix, 7 daily tension-curve pages with chain analyses, and a dissociation diary page when entries exist.
- **Skills Library & *Skillsketten*** — Built-in and custom DBT skills with interactive exercises (including the 4-step STOP skill, Mental Math / Word Finding generators, Bodyscan, Stair Climbing, and a Wise Mind Meditation audio player). When dissociation features are enabled, the Skills tab splits into separate **High Tension** and **Dissociation** lists with independent 5-slot *Skillsketten*.
- **Chain Analysis & Dissociation Diary (*Dissoziationstagebuch*)** — Tapping a high-tension peak (`≥ 7/10`) opens a guided 5-step **Chain Analysis** (*Situation → Thoughts → Feelings → Behavior → Consequences*) or **Dissociation Diary** (*Symptoms → Triggers → Vulnerability & Early Warning Signs → Skills Tried & Helpfulness → Consequences*).
- **Emergency Skill Kit** — Floating button accessible across every tab with a 10-second paced breathing guide, quick crisis/TIPP skills, configurable crisis contacts, and your personal *Skillskette*.
- **English & German** — Full localization (`en` / `de`).

## Privacy & offline-first design

All data stays on your device in an encrypted **SQLite/SQLCipher** database—no account, cloud sync, or tracking required. You can export and restore password-protected `.logbook` backups encrypted with **AES-256-GCM**, and configure optional per-tab local reminder notifications for Goal, Curve, and Log.

## Platforms

| Platform | Status | Notes |
| --- | --- | --- |
| **Android** | Supported | SQLCipher, local notifications, Material You dynamic color |
| **iOS** | Supported | SQLCipher, local notifications |
| **Linux** | Supported | Native SQLite/SQLCipher, local notifications, `.desktop` entry (install `gst-plugins-good` for MP3 playback in Wise Mind Meditation) |
| **macOS** | Supported | Native SQLite/SQLCipher |
| **Windows** | Supported | Native SQLite/SQLCipher |
| **Web** | Scaffold only | Persistence currently relies on `dart:io` / native SQLite |

## Technical overview

- **Framework**: Flutter (Dart `^3.12.0`) with Material 3 and `dynamic_color`
- **State management**: `ChangeNotifier`, `ListenableBuilder`, `InheritedWidget`, and `FutureBuilder`
- **Database**: [Drift](https://drift.simonbinder.eu/) (`schemaVersion = 21` with incremental migrations) backed by `sqlcipher_flutter_libs`
- **Backups**: `PBKDF2-HMAC-SHA256` key derivation with per-backup salt and `AES-256-GCM` encryption (`.logbook` JSON snapshots)
- **PDF reports**: Vector A4 landscape generation via the `pdf` package
- **Notifications**: Timezone-aware local reminders via `flutter_local_notifications`
- **Localization**: Flutter `gen-l10n` ARB files (`en`, `de`)

## Build from source

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.12.0`) and platform build tools for your target OS.

```bash
git clone https://github.com/julia-king-edu/logbook-dbt.git
cd logbook-dbt
flutter pub get
flutter run
```

For release builds, you can pass a custom database key at compile time:

```bash
flutter build apk --dart-define=LOGBOOK_DB_KEY="your-secret-key"
```

Run the test suite with:

```bash
flutter test
```
