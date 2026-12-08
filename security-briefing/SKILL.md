---
name: security-briefing
description: Prepare an IT security briefing with recent news and CVEs. Do not use automatically, only when invoked explicitly.
disable-model-invocation: true
argument-hint: "optional: <Zeitraum>"
---
# Security-Briefing

Erstelle eine Übersicht zu Security News und Schwachstellen. Schreibe auf Deutsch und schreibe humorvoll trotz ernsten Themen. CVE-IDs, Produktnamen und Fachbegriffe bleiben im Original.

Diese Datei ist maßgeblich (Version v2, Stand: 08.12.2026). Weitere Kopien (z. B. unter `~/.config/opencode/skills/security-briefing/`) sind daraus zu synchronisieren.

## 1. Zeitraum festlegen
- Zeitzone: Europe/Zurich — gilt für alle Zeitraumgrenzen, die Montag-Regel und die "Stand:"-Zeile im Titel.
- Kein Zeitraum genannt oder "das Neueste": die letzten 24 Stunden. Ist der Briefing-Tag ein Montag (Europe/Zurich): ab Freitag 00:00 Uhr.
- Grenzwerte nie aus dem Kopf berechnen: Montag-Grenze `TZ=Europe/Zurich date -d 'last friday' +%F`; 24-h-Grenze `TZ=Europe/Zurich date -d '24 hours ago' '+%Y-%m-%d %H:%M'`; Stand-Zeile `TZ=Europe/Zurich date '+%d.%m.%Y %H:%M'`.
- Zeitraum genannt: genau diesen verwenden.
- Zeitraum länger als 14 Tage: nach Wochen gruppieren und höchstens 15 allgemeine Schwachstellen nennen. Die Treffer für die eigenen Systeme immer vollständig auflisten.
- Den verwendeten Zeitraum im Titel nennen.
- Welche Datumsgrenze zählt, hängt von der Kategorie ab: CVEs nach Veröffentlichungsdatum, neu in CISA KEV aufgenommene CVEs nach Aufnahme-Datum, News nach Veröffentlichungsdatum.
- Vor jedem Vergleich Zeitzonen normalisieren: NVD-`published` ist UTC (`TZ=Europe/Zurich date -d '<published>' '+%d.%m.%Y %H:%M'`), KEV-`dateAdded` ist ein Kalenderdatum (inklusiv zählen), Datumsangaben von The Hacker News sind US-Angaben.
- Donnerstag-Lücke: Fällt die KEV-Aufnahme oder Veröffentlichung auf einen Donnerstag VOR der Grenze, zählen solche CVEs in B trotzdem, wenn die Fachpresse im Zeitraum meldet — dann markiert mit "veröffentlicht TT.MM (alt)" plus Hinweis "(KEV/Meldung TT.MM, knapp vor Zeitraum)". Sonst weglassen.
- Eine CVE zählt auch dann, wenn sie älter ist, aber im Zeitraum neu in CISA KEV aufgenommen wurde oder neu als ausgenutzt gilt.
- Fokus des Briefings: neue CVEs (im Zeitraum veröffentlicht), da regelmässig gepatcht wird. Alte CVEs, die neu in KEV aufgenommen oder neu als ausgenutzt gemeldet werden, bleiben erhalten, werden in B aber hinter die neuen CVEs sortiert und mit "veröffentlicht TT.MM (alt)" markiert ("nur relevant, wenn Patchen nachlässt").

## 2. Quellen (Seiten wirklich öffnen, nicht nur Suchtreffer verwenden)
1. CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
2. NVD für CVSS und betroffene Versionen: https://nvd.nist.gov/vuln/detail/<CVE-ID>
3. Fachpresse: BleepingComputer, The Hacker News, SecurityWeek, heise Security
Hinweise auf öffentliche Exploits: Hersteller- und KEV-Angaben, Exploit-DB, glaubwürdige Fachpresse.

Quellen-Ausfall:
- Ist eine Quelle blockiert oder nicht erreichbar, einmal erneut versuchen (z. B. nach Freigabe ausstehender Netzwerk-Freigaben).
- Erlaubte Alternativen für Fachpresse und Warnungen: BSI (Alert-Server) und EU KEV/ENISA.
- Primärquellen (CISA KEV, NVD) werden nie ersetzt: Nicht verfügbar bedeutet keine Daten — im Kurzfazit und unter "Unsicherheiten" klar kennzeichnen, keine Lücken füllen.

Öffnungs-Rezepte (getestet; Werkzeuge vorher prüfen mit `command -v jq perl date` — kein python3 in der Sandbox, `perl` ist der Standard-Fallback für HTML-Aufbereitung; `UA="Mozilla/5.0 (X11; Linux x86_64) Firefox/120.0"`):
- **CISA KEV (JSON-Feed, bevorzugt):** `curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json -o /tmp/opencode/kev.json`; Neuzugänge filtern: `jq -r --arg d "<GRENZE-JJJJ-MM-TT>" '.vulnerabilities[] | select(.dateAdded >= $d) | "\(.cveID) | \(.vendorProject) \(.product) | KEV seit \(.dateAdded) | Ransomware: \(.knownRansomwareCampaignUse)"' /tmp/opencode/kev.json`.
- **NVD API v2:** `curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=<CVE-ID>" -o /tmp/opencode/nvd/<CVE-ID>.json`. Ohne API-Key maximal 5 Requests pro 30 s (zwischen Calls `sleep 7`); bei HTTP 403/429/503 oder leerer Antwort erneut versuchen. Extraktion — ACHTUNG, der Schlüssel ist `.vulnerabilities`, nicht `.results`: `jq -r '.vulnerabilities[0].cve | "pub=\(.published) status=\(.vulnStatus) v31=\(.metrics.cvssMetricV31[0].cvssData.baseScore // "-") src31=\(.metrics.cvssMetricV31[0].source // "-") v40=\(.metrics.cvssMetricV40[0].cvssData.baseScore // "-") src40=\(.metrics.cvssMetricV40[0].source // "-")"' /tmp/opencode/nvd/<CVE-ID>.json`. `totalResults=0` heisst: Die NVD hat die CVE noch nicht analysiert.
- **The Hacker News:** `webfetch` liefert fast nur Navigations-Boilerplate — stattdessen `curl -sL -A "$UA" https://thehackernews.com/ -o /tmp/opencode/thn1.html` cachen (bei Bedarf Folgeseite über "Older Posts"). Artikeldaten mappen: `grep -oE '(Dec|Nov) [0-9]{2}, 2026' /tmp/opencode/thn1.html`. Einzelartikel als Fliesstext (Selektoren wie `class="post-body"` greifen NICHT): `curl -sL -A "$UA" <ARTIKEL-URL> | perl -0777 -pe 's/<script.*?<\/script>//gs; s/<style.*?<\/style>//gs; s/<[^>]+>/ /gs; s/&nbsp;/ /g; s/&amp;/&/g; s/\s+/ /gs' | grep -oE '.{0,80}CVE-[0-9]{4}-[0-9]+.{0,1500}'`.
- **heise:** nur der Allgeims-Feed funktioniert (`https://www.heise.de/rss/heise-atom.xml`); security-spezifische Feeds (`heise-security-atom.xml`, `heise-security.rdf`, `/security/feed/`) liefern 404. Einträge mit Titel/Datum/Link pairen: `curl -sL -A "$UA" https://www.heise.de/rss/heise-atom.xml | perl -0777 -ne 'while(/<entry>(.*?)<\/entry>/gs){$e=$1;($t)=$e=~/<title[^>]*>(.*?)<\/title>/s;($l)=$e=~/<link[^>]*href="([^"]+)"/s;($p)=$e=~/<published>(.*?)<\/published>/s;$t=~s/<!\[CDATA\[|\]\]>//g;print "$p | $t | $l\n";}' | grep -iE 'cve|sicherheits|luecke|lücke|hacker|angriff|ransomware|zero-day|malware|cyber'`.
- **SecurityWeek:** per `webfetch` öffnen (curl-Selektoren wie `td-post-content` liefern nichts); viel Navigations-Boilerplate erwarten, der Artikeltext steht in der Mitte.
- **BleepingComputer:** HTTP 403 ist zu erwarten — einmal gemäß "Quellen-Ausfall" wiederholen, dann auf Alternativen (BSI/EU KEV) wechseln, keine weiteren Versuche.

## 3. Relevanz einstufen
- **A – Betrifft unsere Systeme:** Das Produkt steht auf der Systemliste, unabhängig vom Score und unabhängig vom Veröffentlichungsalter der CVE (Kategorie A folgt nicht dem New-CVE-Focus — der Patch-Stand der eigenen Systeme ist entscheidend). Ist die betroffene Version unklar, als "möglicherweise betroffen – Version prüfen" kennzeichnen.
- **B – Allgemein kritisch:** CVSS ab 9.0 ODER in CISA KEV / aktiv ausgenutzt ODER öffentlicher Exploit/PoC.
- **C – News:** wichtige Vorfälle, Angriffskampagnen und Trends. Bevorzugt mit Bezug zu Hochschulen, Forschung, öffentlicher Verwaltung oder der Schweiz.
- Fällt eine CVE unter A und B, nur unter A aufführen und die Merkmale aus B dort angeben.

## 4. Prüfregeln
- CVE-ID, CVSS-Wert, KEV-Status und betroffene Versionen nur aus einer geöffneten Quelle übernehmen. Nichts schätzen oder erfinden.
- CVSS-Priorität: (1) NVD-analysierter Wert (`cvssMetricV31` mit `source=nvd@nist.gov`), (2) sonst eine NVD-Metrik — 3.1 bevorzugen, sonst 4.0 — immer mit Versionsangabe, (3) sonst Hersteller-Advisory → mit "(Hersteller)" kennzeichnen, (4) sonst "nicht bekannt" eintragen und unter "Unsicherheiten" nennen. Liegen mehrere Scores vor (z. B. 3.1 und 4.0): den 3.1-Wert in der Tabelle führen, den 4.0-Wert in der Kurzbeschreibung notieren. Keinen Schätzwert erfinden.
- "(Hersteller)" kennzeichnen, wenn die Metrik-Source ≠ `nvd@nist.gov` ist UND der NVD-Status `Received` oder `Awaiting Analysis` lautet.
- "veröffentlicht TT.MM (alt)": Das Datum ausschließlich aus der NVD (`published`, nach Europe/Zurich gerechnet). Ist es in keiner geöffneten Quelle verifizierbar, stattdessen "Datum nicht verifizierbar" schreiben.
- B-Limit-Tie-Break: Sind mehr Kandidaten als Platz (höchstens 15), zuerst in der ALT-Gruppe aufsteigend nach CVSS streichen; gestrichene CVEs mit ID unter C oder "Unsicherheiten" weiterführen.
- Jede Zeile braucht mindestens einen Link zur Quelle.
- Doppelte Meldungen zusammenführen.
- Gibt es nichts zu melden, das klar sagen (z. B. "Keine neuen Schwachstellen für unsere Systeme im Zeitraum"). Keine Lücken mit Füllstoff schliessen.

## 5. Ausgabeformat
**Security-Briefing <Team> – <Zeitraum>** (Stand: <Datum, Uhrzeit> Europe/Zurich)
`<Team>` = Team/Agentename aus den Anweisungen des Agenten. Fehlt dort ein Name, den Skill-/Agentennamen verwenden (z. B. "security-briefing").

1. **Kurzfazit:** höchstens 3 Sätze. Dazu eine Ampel mit festen Triggern:
   - 🔴 sofort handeln — mindestens ein A-Item mit KEV-Status/Ausnutzung, oder CVSS ab 9.0 mit bestätigter In-the-Wild-Ausnutzung (KEV) oder öffentlichem Exploit. (Aktive Ausnutzung ist ein stärkeres Signal als bloss öffentlicher Exploit-Code.)
   - 🟠 diese Woche prüfen — A-Items ohne sofortige Ausnutzung, sonst nur B/C
   - 🟢 kein Handlungsbedarf — nichts zu handeln
2. **Handlungsbedarf für unsere Systeme (A)** — Systemliste in dieser Priorität suchen: erst Abschnitt "Systemliste" in den Anweisungen des Agenten (z. B. AGENTS.md), dann `SYSTEMS.md` im Skill-Verzeichnis. Fehlt sie an beiden Orten: Abschnitt weglassen und im Kurzfazit darauf hinweisen ("keine Systemliste gefunden").
   | CVE | System | Betroffene Versionen | CVSS | Ausgenutzt (KEV/in the wild) | Exploit öffentlich | Empfehlung | Quelle |
   - Unklare Version: "nicht bekannt – Version prüfen" in der Spalte "Betroffene Versionen".
3. **Weitere kritische Schwachstellen (B)**, höchstens 15, zweistufig sortiert: zuerst die im Zeitraum veröffentlichten CVEs (KEV/aktiv ausgenutzt → CVSS absteigend → Neueste zuerst), danach ältere CVEs, die im Zeitraum neu in KEV aufgenommen oder neu als ausgenutzt gemeldet wurden — gleiche interne Sortierung, markiert mit "veröffentlicht TT.MM (alt)" plus Hinweis "nur relevant, wenn Patchen nachlässt". Zeitraum >14 Tage: nach Wochen gruppieren (jede Woche als eigener Unterabschnitt mit Wochenkennung).
   | CVE | Produkt | CVSS | Ausgenutzt | Exploit öffentlich | Kurzbeschreibung | Quelle |
4. **Security News (C):** 3–7 Punkte mit je einem Satz und einem Link. Bei weniger als 3 Treffern nur vorhandene Punkte nennen und das klar sagen. C-Punkte dürfen aus gecachten Startseiten/Feeds stammen; Einzelartikel nur öffnen, wenn Details (Versionen, Ausnutzung) fehlen.
5. **Unsicherheiten:** nicht bestätigte Angaben und Quellen, die nicht erreichbar waren. Sind die primären Quellen (CISA KEV, NVD) ganz oder teilweise unerreichbar: das im Kurzfazit und hier nennen, keine Daten erfinden, keine Lücken füllen.

## 6. Runbook und Praxis-Hinweise

Reihenfolge (jeden Schritt nach `/tmp/opencode/` cachen und mit jq/grep/perl an den Dateien weiterarbeiten — nicht erneut fetchen):
1. Zeitraum und Grenze berechnen (§1-Befehle).
2. KEV-JSON laden und `dateAdded >= GRENZE` filtern (§2-Rezept).
3. THN-Startseiten cachen, Artikeldaten mappen, Kandidaten im Zeitraum markieren.
4. NVD im Rate-Limit-Batch für alle KEV-/Ausnutzungs-Kandidaten abfragen (§2-Rezept).
5. Nur die Artikel der B-Kandidaten öffnen (Budget: max. ~6) für betroffene Versionen, Ausnutzungsstatus und Exploit-Hinweise.
6. heise-Feed und SecurityWeek für Fachpresse-News und den C-Abschnitt.
7. Assemblen: Ampel (§5-Trigger), A (nur mit Systemliste), B (Sortierung + Tie-Break §4), C, Unsicherheiten.

- MSRC SUG API (Microsoft): https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/<CVE-ID> — liefert `baseScore`, `vectorString`, `exploited` und Mitigations-Hinweise; Quelle für den CVSS-Wert des Herstellers, wenn die NVD die CVE noch nicht bewertet hat.
- Erfahrene Quellen-Lagen (kann sich ändern): The Hacker News und SecurityWeek sind abrufbar (Rezepte oben); heise nur über den Allgeims-Feed; BleepingComputer liefert häufig HTTP 403 — dann gemäß "Quellen-Ausfall" vorgehen.