---
layout: archive
title: "Lebenslauf"
permalink: /de/cv/
lang: de
alt_url: /en/cv/
author_profile: true
---

{% include base_path %}

Ausbildung
======
* M.Sc. Social and Economic Data Science, Universität Konstanz, Dezember 2026
* B.Ed. Politikwissenschaft & Englisch, Universität Konstanz, 2022

Projekte
======
* **[Logbook](/de/logbook/)** ([GitHub](https://github.com/julia-king-edu/logbook-dbt)) – 2026
  * Lokale Begleit-App für die Dialektisch-Behaviorale Therapie (DBT), entwickelt mit Flutter und Dart
  * Verschlüsselte SQLite/SQLCipher-Speicherung (Drift), AES-256-GCM `.logbook`-Backups, PDF-Berichte, sowie englische und deutsche Lokalisierung

Berufserfahrung
======
* Wintersemester 2024/25: Wissenschaftliche Hilfskraft
  * Universität Konstanz
  * Betreuung: Prof. Termeh Shafie

* Sommersemester 2020, 21, 22, 23, 24: Tutorin (Statistik)
  * Universität Konstanz
  * Koordinationstutorin im Jahr 2024
  * Betreuung: Prof. Susumu Shikano & Prof. Termeh Shafie

* Wintersemester 2021/22, 22/23, 23/24: Tutorin (Methoden der empirischen Sozialforschung)
  * Universität Konstanz
  * Betreuung: Prof. Susumu Shikano

Kenntnisse
======
* Quantitative Methoden & Statistik
* Netzwerkanalyse
* Analyse von Social-Media-Daten
* Natural Language Processing
* App-Entwicklung (Flutter, Dart, SQLite/Drift)
* Lehre
  * Mehrjährige Tutorienerfahrung im Bachelorstudium
  * Didaktische Ausbildung im Rahmen des B.Ed.

Lehre
======
{% assign teaching_de = site.teaching | where: "lang", "de" %}
  <ul>{% for post in teaching_de reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
