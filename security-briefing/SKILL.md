---
name: security-briefing
description: Prepare an IT security briefing with recent news and CVEs. Do not use automatically, only when invoked explicitly.
disable-model-invocation: true
argument-hint: "optional: <Zeitraum>"
---
# Security-Briefing

Erstelle eine Übersicht zu Security News und Schwachstellen. Schreibe auf Deutsch und schreibe humorvoll trotz ernsten Themen. CVE-IDs, Produktnamen und Fachbegriffe bleiben im Original.

## 1. Zeitraum festlegen
- Zeitzone: Europe/Zurich — gilt für alle Zeitraumgrenzen, die Montag-Regel und die "Stand:"-Zeile im Titel.
- Kein Zeitraum genannt oder "das Neueste": die letzten 24 Stunden. Ist der Briefing-Tag ein Montag (Europe/Zurich): ab Freitag 00:00 Uhr.
- Zeitraum genannt: genau diesen verwenden.
- Zeitraum länger als 14 Tage: nach Wochen gruppieren und höchstens 15 allgemeine Schwachstellen nennen. Die Treffer für die eigenen Systeme immer vollständig auflisten.
- Den verwendeten Zeitraum im Titel nennen.
- Welche Datumsgrenze zählt, hängt von der Kategorie ab: CVEs nach Veröffentlichungsdatum, neu in CISA KEV aufgenommene CVEs nach Aufnahme-Datum, News nach Veröffentlichungsdatum.
- Eine CVE zählt auch dann, wenn sie älter ist, aber im Zeitraum neu in CISA KEV aufgenommen wurde oder neu als ausgenutzt gilt.

## 2. Quellen (Seiten wirklich öffnen, nicht nur Suchtreffer verwenden)
1. CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
2. NVD für CVSS und betroffene Versionen: https://nvd.nist.gov/vuln/detail/<CVE-ID>
4. Fachpresse: BleepingComputer, The Hacker News, SecurityWeek, heise Security
Hinweise auf öffentliche Exploits: Hersteller- und KEV-Angaben, Exploit-DB, glaubwürdige Fachpresse.

## 3. Relevanz einstufen
- **A – Betrifft unsere Systeme:** Das Produkt steht auf der Systemliste, unabhängig vom Score. Ist die betroffene Version unklar, als "möglicherweise betroffen – Version prüfen" kennzeichnen.
- **B – Allgemein kritisch:** CVSS ab 9.0 ODER in CISA KEV / aktiv ausgenutzt ODER öffentlicher Exploit/PoC.
- **C – News:** wichtige Vorfälle, Angriffskampagnen und Trends. Bevorzugt mit Bezug zu Hochschulen, Forschung, öffentlicher Verwaltung oder der Schweiz.
- Warnungen von BACS bzw. SWITCH-CERT werden nur in Ausgabeformat-Punkt 4 geführt, nicht als B (siehe dort).
- Fällt eine CVE unter A und B, nur unter A aufführen und die Merkmale aus B dort angeben.

## 4. Prüfregeln
- CVE-ID, CVSS-Wert, KEV-Status und betroffene Versionen nur aus einer geöffneten Quelle übernehmen. Nichts schätzen oder erfinden.
- CVSS: Basiswert und Version aus der NVD. Hat die NVD noch nicht bewertet, den Wert des Hersteller-Advisorys verwenden und mit "(Hersteller)" kennzeichnen. Gibt es nirgends einen Wert, "nicht bekannt" eintragen und unter "Unsicherheiten" nennen — keinen Schätzwert erfinden.
- Jede Zeile braucht mindestens einen Link zur Quelle.
- Doppelte Meldungen zusammenführen.
- Gibt es nichts zu melden, das klar sagen (z. B. "Keine neuen Schwachstellen für unsere Systeme im Zeitraum"). Keine Lücken mit Füllstoff schliessen.

## 5. Ausgabeformat
**Security-Briefing <Team> – <Zeitraum>** (Stand: <Datum, Uhrzeit> Europe/Zurich)
`<Team>` = Team/Agentename aus den Anweisungen des Agenten.

1. **Kurzfazit:** höchstens 3 Sätze. Dazu eine Ampel mit festen Triggern:
   - 🔴 sofort handeln — mindestens ein A-Item mit KEV-Status/Ausnutzung, oder CVSS ab 9.0 mit öffentlichem Exploit
   - 🟠 diese Woche prüfen — A-Items ohne sofortige Ausnutzung, sonst nur B/C
   - 🟢 kein Handlungsbedarf — nichts zu handeln
2. **Handlungsbedarf für unsere Systeme (A)** — nur vorhanden, wenn eine Systemliste in den Anweisungen des Agenten steht; sonst weglassen und im Kurzfazit darauf hinweisen ("keine Systemliste gefunden").
   | CVE | System | Betroffene Versionen | CVSS | Ausgenutzt (KEV/in the wild) | Exploit öffentlich | Empfehlung | Quelle |
   - Unklare Version: "nicht bekannt – Version prüfen" in der Spalte "Betroffene Versionen".
3. **Weitere kritische Schwachstellen (B)**, höchstens 15, sortiert nach Dringlichkeit: KEV/aktiv ausgenutzt → CVSS absteigend → Neueste zuerst. Zeitraum >14 Tage: nach Wochen gruppieren (jede Woche als eigener Unterabschnitt mit Wochenkennung).
   | CVE | Produkt | CVSS | Ausgenutzt | Exploit öffentlich | Kurzbeschreibung | Quelle |
5. **Security News (C):** 3–7 Punkte mit je einem Satz und einem Link. Bei weniger als 3 Treffern nur vorhandene Punkte nennen und das klar sagen. Schweiz-Warnungen (Punkt 4) zählen nicht mit.
6. **Unsicherheiten:** nicht bestätigte Angaben und Quellen, die nicht erreichbar waren. Sind die primären Quellen (CISA KEV, NVD, BACS, SWITCH-CERT) ganz oder teilweise unerreichbar: das im Kurzfazit und hier nennen, keine Daten erfinden, keine Lücken füllen.
