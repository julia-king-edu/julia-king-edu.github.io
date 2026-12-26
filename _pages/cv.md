---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* M.Sc. Social and Economic Data Science, University of Konstanz, December 2026
* B.Ed. Political Science & English, University of Konstanz, 2022

Projects
======
* **[Logbook](/logbook/)** ([GitHub](https://github.com/julia-king-edu/logbook-dbt)) — 2026
  * Local-first Dialectical Behavior Therapy (DBT) companion app built with Flutter and Dart
  * Encrypted SQLite/SQLCipher storage (Drift), AES-256-GCM `.logbook` backups, vector A4 landscape PDF reporting, and English/German localization

Work experience
======
* Winter 2024: Research Assistant
  * University of Konstanz
  * Supervisor: Prof. Termeh Shafie
  
* Summer 2020, 21, 22, 23, 24: Tutor (Statistics)
  * University of Konstanz
  * Head Tutor in 2024
  * Supervisor: Prof. Susumu Shikano & Prof. Termeh Shafie

* Winter 2021, 22, 23: Tutor (Empirical Research Methods)
  * University of Konstanz
  * Supervisor: Prof. Susumu Shikano
  
Skills
======
* Quantitative Methods & Statistics
* Network Analysis
* Social Media Data Analysis
* Natural Language Processing
* App Development (Flutter, Dart, SQLite/Drift)
* Teaching
  * Several years of undergraduate tutoring experience
  * Didactic training during B.Ed.

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
