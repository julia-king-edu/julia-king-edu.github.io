---
layout: single
title: "Logbook"
permalink: /en/logbook/
lang: en
alt_url: /de/logbook/
author_profile: true
excerpt: "A free, local companion app for Dialectical Behavior Therapy (DBT) on Android. Digitizes Weekly Protocol, 24-hour Tension Curve, Skills Chain, and Dissociation Diary. Supports PDF export for therapy."
og_image: logbook/en/feature_graphic.png
redirect_from:
  - /logbook/
  - /loogbook/
---

![Logbook app icon](/images/logbook/icon.png){: .lb-logo } Logbook digitizes classic DBT worksheets (*Weekly Protocol*, *Tension Curve*, *Dissociation Diary*) into clear tabs. A PDF export in a familiar format makes sharing with therapists easy.
{: .lb-intro }

[Install on Android](#installation-android){: .btn .btn--primary} [Download APK](https://github.com/julia-king-edu/logbook-dbt/releases/latest){: .btn .btn--inverse} [Source on GitHub](https://github.com/julia-king-edu/logbook-dbt){: .btn .btn--inverse}

## Screenshots

*Click any screenshot to enlarge.*

{% include logbook-screenshots.html lang="en" %}

## Installation (Android)

Logbook is distributed directly via GitHub Releases.

### Option 1: Obtainium (Recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) installs Logbook directly from GitHub Releases and enables automatic updates.

1. Install **Obtainium** from the [Obtainium Website](https://obtainium.imranr.dev/) or F-Droid.
2. Click [add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.jk.logbook%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fjulia-king-edu%2Flogbook-dbt%22%2C%22author%22%3A%22julia-king-edu%22%2C%22name%22%3A%22Logbook%22%7D){: .btn .btn--primary}. This opens the Obtainium app. *(Alternatively, manually in Obtainium: **Add App** → paste `https://github.com/julia-king-edu/logbook-dbt` into **App Source URL** → **Add**.)*
3. If prompted, allow Obtainium to install apps.
4. Obtainium notifies you when new versions are available.

### Option 2: Direct APK Download

Download the latest installation file from [GitHub Releases](https://github.com/julia-king-edu/logbook-dbt/releases) and open it on your device.

[Download Installation File](https://github.com/julia-king-edu/logbook-dbt/releases/latest){: .btn .btn--inverse}

1. Tap the button above and save the `.apk` file.
2. Open the downloaded file.
3. If prompted, allow your browser or file explorer to install apps.
4. Tap **Install**.

*With this option, updates need to be downloaded and installed manually.*

<details class="lb-details" markdown="1">
<summary>Why isn't the app on the Play Store?</summary>

Logbook is a free, open-source personal project distributed outside Google Play via GitHub Releases and Obtainium. To publish the app on the Play Store, I would have to represent a company or organization, which is why I offer it through these channels instead. Because of this, Android may show a one-time prompt asking you to allow **Install unknown apps** (for your browser, Files app, or Obtainium) or a general Google Play Protect notice. This is normal for open-source apps outside the Play Store.

The entire source code, version history, and privacy details can be inspected on [GitHub](https://github.com/julia-king-edu/logbook-dbt) before installing.

</details>

## Features

- **Daily & Weekly Goals** — Week-based goals page for planning daily goals. Entered goals appear in the Daily Protocol for end-of-day evaluation and are included in the weekly PDF report.
- **24-Hour Tension Curve & Widget** — Easily add, edit, or delete tension points with a freely selectable day start time (e.g. `04:00 → 04:00`) and interval (max. 1 point per **30 min**, **1 hour**, or **2 hours**). Includes a home-screen widget with adjustable background transparency.
- **Daily Protocol (*Wochenprotokoll*)** — Card-based daily protocol with daily goal evaluation, daily events (pleasant event, unpleasant event, self-efficacy moment), distress, self-compassion, suicidal ideation, *New Ways*, problem behaviors (urge & action), and more. All fields are freely customizable.
- **Weekly Review & PDF Export** — Summarizes weekly goals, events of the week, weekly protocol, average tension curve, weekly completeness, and more. Allows exporting a printable A4 PDF modeled after classic DBT worksheets.
- **Skills Library & Skill Chains** — Includes a selection of predefined skills (grouped into high distress, crisis survival, emotion regulation, and mindfulness). Custom skills can be added. When dissociation features are enabled, separate skill chains can be set up for **High Tension** and **Dissociation**.
- **Crisis Safety, Chain Analysis & Dissociation Diary** — High tension (`≥ 7/10`) or elevated suicidal ideation opens a popup with your skill chain and emergency contacts. The popup is also always reachable via the emergency button in the bottom right. At high tension, you can fill out a **Chain Analysis** or the **Dissociation Diary** so the situation can be discussed in therapy.
- **Optional Dissociation Features** — All dissociation-related features can be enabled or disabled in settings. This keeps the app simpler when dissociation is not a concern.
- **Settings & Reminders** — Global settings (theme, English/German, default launch tab, day start time, and customizable week start day to match your therapy schedule) are available on every tab, while tab-specific settings stay split across their respective tabs. Reminders can optionally be set per tab.

[Open Sample Weekly Report (PDF)](/files/logbook/example-weekly-report-en.pdf){: .btn .btn--inverse}

*Note: The sample PDF starts on Friday (Friday–Thursday) to match a hypothetical user with therapy sessions on Fridays—any weekday can be set as the first day of the week in settings.*

## Data safety & privacy

- **No data shared with third parties:** no connection to external servers, no accounts, no cloud sync, no tracking, and no ads.
- **Stored locally & encrypted:** all entries are stored exclusively locally in an encrypted SQLite/SQLCipher database.
- **Cloud backup disabled:** Android Auto Backup and device-to-device transfer are explicitly turned off.
- **Encrypted backups:** export and restore `.logbook` snapshots with **AES-256-GCM encryption** and a password you choose.

Full privacy details and source code for verification: [PRIVACY.md](https://github.com/julia-king-edu/logbook-dbt/blob/main/PRIVACY.md).

**Disclaimer:** Logbook is a self-help app developed in my free time to digitize DBT worksheets. It is **not** a medical device and does not replace professional care or emergency services. If you are in immediate danger, contact your local emergency number.
{: .notice--warning }

## Feedback & bug reports

Found a bug, have a feature idea, or general feedback? Please open an issue on GitHub.

[Open GitHub Issues](https://github.com/julia-king-edu/logbook-dbt/issues){: .btn .btn--inverse}

<details class="lb-details" markdown="1">
<summary>For developers: Build from source &amp; technical details</summary>

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.12.0`)
- Platform build tools for your target OS (Android Studio / Xcode / Linux CMake & GTK / Visual Studio)

### Build & run from source

```bash
git clone https://github.com/julia-king-edu/logbook-dbt.git
cd logbook-dbt
flutter pub get
# Optional: regenerate Drift database code
dart run build_runner build --delete-conflicting-outputs
flutter run
```

For release builds, you can pass a custom database key at compile time:

```bash
flutter build apk --dart-define=LOGBOOK_DB_KEY="your-secret-key"
```

### Technical overview

- **Framework:** Flutter (Dart `^3.12.0`) with Material 3 and `dynamic_color`.
- **State management:** Lightweight `ChangeNotifier`, `ListenableBuilder`, `InheritedWidget`, and `FutureBuilder`.
- **Local persistence:** [Drift](https://drift.simonbinder.eu/) (`schemaVersion = 21` with incremental migrations `1 → 21` and modular DAOs) backed by `NativeDatabase` and `sqlcipher_flutter_libs`.
- **Encrypted backups:** `PBKDF2-HMAC-SHA256` key derivation with per-backup 16-byte salt and `AES-256-GCM` encryption (`.logbook` JSON snapshots, backward-compatible with v1 HKDF).
- **Vector PDF reports:** A4 landscape generation via the `pdf` package with embedded Unicode fonts (`Liberation Sans`).
- **Notifications:** Timezone-aware local daily reminders via `flutter_local_notifications` and `timezone`.
- **Localization:** Flutter `gen-l10n` ARB files (`en` / `de`).

</details>
