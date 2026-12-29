---
layout: single
title: "Logbook"
permalink: /de/logbook/
lang: de
alt_url: /en/logbook/
author_profile: true
redirect_from:
  - /logbook/de/
excerpt: "Eine kostenlose, lokale Begleit-App für die Dialektisch-Behaviorale Therapie (DBT) auf Android. Digitalisiert Wochenprotokoll, 24-Stunden-Spannungskurve, Skillskette und Dissoziationstagebuch. Erlaubt PDF-Export für die Therapie."
og_image: logbook/de/feature_graphic.png
---

![Logbook App-Icon](/images/logbook/icon.png){: .lb-logo } Logbook digitalisiert klassische DBT-Arbeitsblätter (*Wochenprotokoll*, *Spannungskurve*, *Dissoziationstagebuch*) in übersichtliche Tabs. Ein PDF-Export im gewohnten Format erleichtert den Austausch mit Therapeut:innen.
{: .lb-intro }

[Auf Android installieren](#installation-android){: .btn .btn--primary} [APK herunterladen](https://github.com/julia-king-edu/logbook-dbt/releases/latest){: .btn .btn--inverse} [Quellcode auf GitHub](https://github.com/julia-king-edu/logbook-dbt){: .btn .btn--inverse}

## Screenshots

*Zum Vergrößern antippen.*

{% include logbook-screenshots.html lang="de" %}

## Installation (Android)

Logbook wird direkt über GitHub Releases bereitgestellt.

### Option 1: Obtainium (Empfohlen)

[Obtainium](https://github.com/ImranR98/Obtainium) installiert Logbook direkt aus den GitHub Releases und ermöglicht automatische Updates.

1. Installiere **Obtainium** über die [Obtainium Website](https://obtainium.imranr.dev/) oder F-Droid.
2. [Zu Obtainium hinzufügen](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.jk.logbook%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fjulia-king-edu%2Flogbook-dbt%22%2C%22author%22%3A%22julia-king-edu%22%2C%22name%22%3A%22Logbook%22%7D){: .btn .btn--primary} anklicken. Die Obtainium App öffnet sich. *(Alternativ manuell in Obtainium: **Hinzufügen** → `https://github.com/julia-king-edu/logbook-dbt` bei **Quell-URL der App** einfügen → **+**.)*
3. Falls nötig, bestätige, dass Obtainium Apps installieren darf.
4. Obtainium benachrichtigt, sobald neue Versionen verfügbar sind.

### Option 2: Direkter APK-Download

Lade die neueste Installationsdatei aus [GitHub Releases](https://github.com/julia-king-edu/logbook-dbt/releases) herunter und öffne sie auf deinem Gerät.

[Installationsdatei herunterladen](https://github.com/julia-king-edu/logbook-dbt/releases/latest){: .btn .btn--inverse}

1. Tippe auf den oberen Button und speichere die `.apk`-Datei.
2. Öffne die heruntergeladene Datei.
3. Falls nötig, bestätige, dass dein Browser/File Explorer Apps installieren darf.
4. Tippe auf **Installieren**.

*Bei dieser Option müssen Updates manuell heruntergeladen und installiert werden.*

<details class="lb-details" markdown="1">
<summary>Warum finde ich die App nicht im Play Store?</summary>

Logbook ist ein kostenloses, quelloffenes Privatprojekt und wird außerhalb des Google Play Store über GitHub Releases und Obtainium verteilt. Um die App im Play Store anbieten zu können, müsste ich eine Firma/Organisation repräsentieren, weshalb ich sie über diese Wege anbiete. Deshalb zeigt Android ggf. einmalig eine Rückfrage, um **Unbekannte Apps installieren** (für Browser, Dateien-App oder Obtainium) zu erlauben, oder einen allgemeinen Hinweis von Google Play Protect. Das ist bei Open-Source-Apps außerhalb des Play Store normal.

Der gesamte Quellcode, die Versionshistorie und die Datenschutzdetails sind vor der Installation auf [GitHub](https://github.com/julia-king-edu/logbook-dbt) einsehbar.

</details>

## Funktionen

- **Tages- & Wochenziele** — Wochenbasierte Ziel-Seite zur Planung täglicher Ziele. Eingetragene Ziele tauchen im Tagesprotokoll zur Auswertung am Tagesende auf und sind im wöchentlichen PDF-Bericht enthalten.
- **24-Stunden-Spannungskurve & Widget** — Einfaches Eintragen, Bearbeiten oder Löschen von Spannungspunkten mit frei wählbarem Tagesbeginn (z. B. `04:00 → 04:00`) und Intervall (max. 1 Punkt pro **30 Min.**, **1 Stunde** oder **2 Stunden**). Inkl. Homescreen-Widget mit einstellbarer Hintergrundtransparenz.
- **Tagesprotokoll (*Wochenprotokoll*)** — Kartenbasiertes Tagesprotokoll mit Tagesziel-Auswertung, Tagesevents (angenehmes Ereignis, unangenehmes Ereignis, selbstwirksamer Moment), Not/Leid, Selbstmitgefühl, Suizidgedanken, *Neuen Wegen*, Problemverhalten (Drang & Handlung), .... Alle Felder sind frei anpassbar.
- **Wochenrückblick & PDF-Export** — Fasst Wochenziele, Ereignisse der Woche, Wochenprotokoll, durchschnittlichen Spannungsverlauf, Vollständigkeit der Woche, ... zusammen. Export einer druckbaren A4-PDF, deren Layout klassischen DBT-Blättern nachempfunden wurde, ist möglich.
- **Skills-Bibliothek & Skillsketten** — Die App enthält eine Auswahl vordefinierter Skills (aufgeteilt in Hochstress, Krisenbewältigung, Gefühlsregulation, Achtsamkeit). Eigene Skills können ergänzt werden. Bei aktivierten Dissoziationsfunktionen können für **Hochspannung** und **Dissoziation** getrennte Skillsketten angelegt werden.
- **Krisensicherheit, Verhaltensanalyse & Dissoziationstagebuch** — Hohe Anspannung (`≥ 7/10`) oder erhöhte Suizidgedanken öffnen ein Popup mit Skillskette und Notfallkontakten. Das Popup ist auch jederzeit über den Notfall-Button unten rechts erreichbar. Bei hoher Anspannung kann eine **Verhaltensanalyse** oder das **Dissoziationstagebuch** ausgefüllt werden, damit die Situation in der Therapie besprochen werden kann.
- **Optionale Dissoziationsfunktionen** — In den Einstellungen können alle auf Dissoziationen bezogenen Funktionen aktiviert oder deaktiviert werden. So bleibt die App übersichtlicher, wenn Dissoziationen kein Thema sind.
- **Einstellungen & Erinnerungen** — Globale Einstellungen (Theme, Deutsch/Englisch, Start-Tab, Tagesbeginn und frei wählbarer Wochenbeginn passend zum Therapierhythmus) sind auf jedem Tab verfügbar, tab-spezifische Einstellungen bleiben auf den jeweiligen Tabs aufgeteilt. Erinnerungen lassen sich optional pro Tab einstellen.

[Beispiel-Wochenbericht öffnen (PDF)](/files/logbook/beispiel-wochenbericht-de.pdf){: .btn .btn--inverse}

*Hinweis: Der Beispielbericht beginnt am Freitag (Freitag–Donnerstag), passend zu einer hypothetischen Person mit Therapiesitzungen am Freitag – in den Einstellungen lässt sich jeder Wochentag als erster Tag der Woche festlegen.*

## Datenschutz & Sicherheit

- **Keine Weitergabe an Dritte:** keine Verbindung zu externen Servern, keine Konten, kein Cloud-Sync, kein Tracking und keine Werbung.
- **Lokal & verschlüsselt gespeichert:** alle Einträge werden ausschließlich lokal in einer verschlüsselten SQLite/SQLCipher-Datenbank gespeichert.
- **Cloud-Backup deaktiviert:** Android Auto-Backup und Geräteübertragung sind explizit abgeschaltet.
- **Verschlüsselte Backups:** Export und Wiederherstellung von `.logbook`-Snapshots mit **AES-256-GCM-Verschlüsselung** und selbst gewähltem Passwort.

Vollständige Datenschutzdetails und Quellcode zur Überprüfung: [PRIVACY.md](https://github.com/julia-king-edu/logbook-dbt/blob/main/PRIVACY.md).

**Haftungsausschluss:** Logbook ist eine in meiner Freizeit entwickelte Selbsthilfe-App zur Digitalisierung von DBT-Arbeitsblättern. Sie ist **kein** Medizinprodukt und ersetzt keine professionelle Versorgung oder Notfalldienste. Wende dich in akuter Gefahr bitte an deinen örtlichen Notruf.
{: .notice--warning }

## Feedback & Fehlermeldungen

Fehler gefunden, Idee für eine Funktion oder allgemeines Feedback? Dann erstelle bitte ein Issue auf GitHub.

[GitHub Issues öffnen](https://github.com/julia-king-edu/logbook-dbt/issues){: .btn .btn--inverse}

<details class="lb-details" markdown="1">
<summary>Für Entwickler:innen: Selbst kompilieren &amp; technische Details</summary>

### Voraussetzungen

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.12.0`)
- Plattform-Build-Tools für das Ziel-Betriebssystem (Android Studio / Xcode / Linux CMake & GTK / Visual Studio)

### Aus dem Quellcode bauen & starten

```bash
git clone https://github.com/julia-king-edu/logbook-dbt.git
cd logbook-dbt
flutter pub get
# Optional: Drift-Datenbankcode neu generieren
dart run build_runner build --delete-conflicting-outputs
flutter run
```

Für Release-Builds lässt sich ein eigener Datenbankschlüssel beim Kompilieren übergeben:

```bash
flutter build apk --dart-define=LOGBOOK_DB_KEY="your-secret-key"
```

### Technische Übersicht

- **Framework:** Flutter (Dart `^3.12.0`) mit Material 3 und `dynamic_color`.
- **State Management:** Leichtgewichtige `ChangeNotifier`, `ListenableBuilder`, `InheritedWidget` und `FutureBuilder`.
- **Lokale Persistenz:** [Drift](https://drift.simonbinder.eu/) (`schemaVersion = 21` mit inkrementellen Migrationen `1 → 21` und modularen DAOs) auf Basis von `NativeDatabase` und `sqlcipher_flutter_libs`.
- **Verschlüsselte Backups:** `PBKDF2-HMAC-SHA256`-Schlüsselableitung mit zufälligem 16-Byte-Salt und `AES-256-GCM`-Verschlüsselung (`.logbook`-JSON-Snapshots, abwärtskompatibel mit v1-HKDF).
- **Vektor-PDF-Berichte:** A4-Querformat über das `pdf`-Paket mit eingebetteten Unicode-Schriften (`Liberation Sans`).
- **Benachrichtigungen:** Tägliche, zeitzonenbewusste Erinnerungen über `flutter_local_notifications` und `timezone`.
- **Lokalisierung:** Flutter `gen-l10n` `.arb`-Dateien (`en` / `de`).

</details>
