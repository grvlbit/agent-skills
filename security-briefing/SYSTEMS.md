# Systemliste für security-briefing (Kategorie A)

Spalten:
- **System (intern):** wie das System im Briefing bezeichnet wird.
- **KEV-Match:** Paar-Regel `A|B` — `vendorProject` matcht `A` UND `product` matcht `B`
  (beide case-insensitiv, als Teilstring). `—` = kein KEV-Eintrag erwartet
  (Feed-Matching deckt diese Systeme über THN/heise/NVD ab).
  Wortgrenzen (`\b`) sind nur dort gesetzt, wo eine bekannte Substring-Falle besteht
  (`cuda` ↔ "BaRRAcudaDA", `jq`, `ood`); die übrigen Patterns sind spezifisch genug.
- **Feed-Pattern:** Regex (case-insensitive) für Titel/Text von THN-, heise- und SecurityWeek-Kandidaten
  sowie NVD-Treffer, um Produkte auf dieser Liste zu erkennen.

Kommentare: Zeilen, die mit `#` beginnen, ignorieren. In der Tabelle ist `|` in Regexes als `\|`
escapt (Markdown-Tabellen-Escaping). **Vor der Verwendung in grep/jq alle `\|` zu `|` entescen** —
in ERE und jq-Regexes ist `\|` ein literales Pipe-Zeichen und matchet dann nichts.

| System (intern)             | KEV-Match (Regex) | Feed-Pattern (Regex)                           | Anmerkungen |
|-----------------------------|-------------------|------------------------------------------------|-------------|
| Rocky Linux 9 Hosts         | Linux\|Kernel     | rocky linux                                    | Distro-Hosts: Kernel-CVEs laufen über `Linux\|Kernel` (32 KEV-Einträge, Stand 12/2026) |
| Ubuntu 24.04 Hosts          | Linux\|Kernel     | ubuntu                                         | dito |
| Ubuntu 26.04 Hosts          | Linux\|Kernel     | ubuntu                                         | dito |
| Standard-Linux-Tools        | OpenBSD\|OpenSSH  | openssh\|open_ssh\|postfix\|wget\|curl\|\bjq\b | sshd hat KEV-Eintrag; curl/wget/jq/postfix haben keine eigenen KEV-Einträge |
| IBM Storage Scale ESS 3500  | —                 | storage scale\|ess3500\|gpfs                   | kein KEV-Eintrag |
| Open OnDemand               | —                 | open ondemand\|\bond\b                         | kein KEV-Eintrag |
| Apache HTTPD                | Apache\|HTTP Server | httpd\|apache.{0,30}http                     | KEV: vendor=Apache, product=HTTP Server; bewusst kein nacktes `apache` — sonst würden Solr/Kafka/Tomcat-News als A-Kandidaten ins Budget ziehen |
| NGINX                       | —                 | nginx                                          | kein KEV-Eintrag |
| PostgreSQL                  | —                 | postgres                                       | kein KEV-Eintrag |
| Ansible                     | —                 | ansible                                        | kein KEV-Eintrag |
| Huawei OceanStor Pacific 9550 | —               | oceanstor\|huawei.{0,30}stor                  | kein KEV-Eintrag; bewusst kein nacktes `huawei` — sonst matcht jede Huawei-News, die nichts mit dem Storage zu tun hat |
| NVIDIA CUDA                 | —                 | \bcuda\b                                       | Substring-Falle: "barracuda" ausschließen |
| vLLM                        | —                 | vllm                                           | kein KEV-Eintrag |
| LiteLLM                     | BerriAI\|LiteLLM  | litellm                                        | Vendor in KEV ist "BerriAI", nicht "LiteLLM" (4 KEV-Einträge) |

## jq-Abgleich KEV gegen diese Liste

Alle KEV-Match-Paare aus der Tabelle (Zeilen mit `—` entfallen) als JSON-Array bauen und in
einem Pass gegen den Katalog laufen lassen — kein zusätzlicher Fetch, die `kev.json` ist ja
schon gecacht. Das Array im Rezept unten ist ein **Beispiel** (Stand: Katalog 2026.12.07):
Bei jeder Änderung an der Tabelle muss es neu abgeleitet werden, sonst werden z. B. neu
aufgenommene Systeme nie geprüft:

```bash
jq -r --argjson pairs '[["Linux","Kernel"],["OpenBSD","OpenSSH"],["Apache","HTTP Server"],["BerriAI","LiteLLM"]]' \
  '.vulnerabilities[] | . as $v
   | select(any($pairs[]; . as $p | ($v.vendorProject | test($p[0]; "i")) and ($v.product | test($p[1]; "i"))))
   | "\(.cveID) | \(.vendorProject) | \(.product) | KEV seit \(.dateAdded) | \(.requiredAction) | bis \(.dueDate)"' \
  /tmp/opencode/kev.json
```

Paar-Matching statt eines einzelnen `A|B|C`-Regex, damit z. B. nicht `Android Kernel` oder
`Apache LiteLLM` (Kreuzungen) fälschlich treffen. Verifiziert gegen Katalog 2026.12.07:
41 Treffer (Linux|Kernel 32, Apache|HTTP Server 4, BerriAI|LiteLLM 4, OpenBSD|OpenSSH 1),
keine Barracuda-Fehltreffer. Achtung jq-Falle: Innerhalb von `any($pairs[]; ...)` ist `.` das
jeweilige Paar, nicht das Vulnerability-Objekt — deshalb `$v` (und `$p`) binden, wie im Rezept.

## Feed-Matching (Kandidaten aus THN/heise/SecurityWeek)

Die Feed-Patterns nach Entescaping (`\|` → `|`, s. oben) zu einer case-insensitiven Alternative
vereinen und gegen Titel (und bei Verdacht gegen den Artikeltext) prüfen. Treffer sind
A-Kandidaten und werden in NVD/Artikel (Runbook Schritt 5/6, innerhalb des Budgets) eingezogen.

**30-Tage-Gate:** Treffer aus Paar- oder Feed-Matching sind nur A-Kandidaten, wenn das CVE am
Briefing-Stand weniger als 30 Tage alt ist (NVD-`published`; Gate-Definition in SKILL.md §4).
Nicht verifizierbares Alter: Eintrag bleibt mit Marker "Alter nicht verifizierbar" stehen.
