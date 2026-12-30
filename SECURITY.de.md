# Sicherheitsrichtlinie & Sicherheitslage

[🇬🇧 English Version](SECURITY.md)

`swiss-procurement-mcp` ist ein rein lesender, PII-freier
Public-Open-Data-MCP-Server. Er kapselt ausschliesslich die nicht
authentifizierten Lese-Endpoints der simap.ch-API. Dieses Dokument beschreibt die
aktuelle Sicherheitslage sowie die **akzeptierten Risiken** für Kontrollen, die
für dieses Server-Profil bewusst zurückgestellt werden.

Er wurde gegen den internen MCP-Best-Practice-Katalog (die Portfolio-Methodik
`mcp-audit`, 68 Checks / 8 Kategorien) geprüft. Der jüngste Lauf
(`audits/2026-07-28T052316-Z-swiss-procurement-mcp/`) ergab **23 pass / 9
partial / 0 fail** über die 32 anwendbaren Checks — **produktionsreif, kein
offenes Fail**. Die vollständigen Berichte liegen unter `audits/`.

Vier Läufe gegen denselben Katalog-Hash und dieselbe Anwendbarkeit machen den
Verlauf aussagekräftig: 15/16/1 → 20/11/1 → 21/11/0 → 23/9/0.

## Schwachstelle melden

Bitte eröffnen Sie ein privates Security Advisory im GitHub-Repository oder
kontaktieren Sie die in `README.md` genannte verantwortliche Person. Erstellen Sie
für ausnutzbare Schwachstellen **keine** öffentlichen Issues.

## Zusammenfassung der Sicherheitslage

Alle Tools **fragen** die simap.ch-Beschaffungsplattform nur ab — es gibt keinen
Schreibpfad, keine Benutzer-Authentifizierung und keine Personendaten. Bereits
umgesetzte Härtung:

| Bereich | Kontrolle |
|---|---|
| Egress | Jede Anfrage geht an eine einzige, fest verdrahtete HTTPS-Basis-URL (`https://www.simap.ch/api`, `SIMAP_BASE`); der Aufrufer gibt nie einen Host an, und jede Anfrage wird vor dem Senden gegen eine `ALLOWED_HOSTS`-Allow-List geprüft (SEC-021, siehe `docs/network-egress.md`) |
| TLS | Zertifikatsprüfung standardmässig aktiv (httpx-Standard; nie deaktiviert) |
| Transport | Standardmässig stdio — stdout für den JSON-RPC-Stream reserviert; HTTP-Transporte (`MCP_TRANSPORT=sse\|streamable-http`) binden an Loopback (`127.0.0.1`), ausser `MCP_HOST`/`HOST=0.0.0.0` wird explizit gesetzt (SEC-016) |
| Input | Pydantic-v2-Validierung für jedes Tool-Input; Kantons-IDs, Verfahrens- und Publikationstypen werden gegen feste Allow-Lists geprüft und mit umsetzbarem Fehler abgewiesen (z. B. `ZH` statt `CH-ZH`) |
| Secrets | Keine API-Keys oder Zugangsdaten — die gekapselten simap-Endpoints sind vollständig öffentlich. Das nötige Session-Cookie wird transparent vom HTTP-Client bezogen und ist kein Geheimnis |
| Fehler | Upstream-4xx-Antworten werden auf 300 Zeichen gekürzt; Netzwerkfehler liefern einen generischen `degraded`-Envelope. Es werden keine Stack-Traces an das Modell gegeben |
| Stdout | Reserviert für den JSON-RPC-Stream; der Server schreibt keine Logs nach stdout |
| Umfang | Die rund 200 schreibenden, `my/`- und OIDC-geschützten simap-Endpoints (Publikation, Einreichung) werden bewusst nicht gekapselt |
| Tests | respx-mockierte Unit-Suite bei jedem PR (3.11/3.12/3.13/3.14); Live-API-Tests auf einen Nightly-Job beschränkt |

## Audit-Findings (26.07.2026)

> **Stand dieses Abschnitts: 0.2.0.** Die fortlaufende Aufzeichnung — was jedes
> Release seither geschlossen hat, bis 0.16.0 — steht ausschliesslich in
> [`SECURITY.md`](SECURITY.md#audit-findings). Die Liste unten ist historisch
> korrekt, aber nicht mehr vollständig; sie wird hier bewusst nicht dupliziert,
> weil zwei parallel gepflegte Chroniken genau so auseinanderlaufen wie es hier
> bereits geschehen ist. Die Bewertungen weiter unten — akzeptierte Risiken,
> Lethal-Trifecta, Re-Evaluierungs-Auslöser — sind aktuell.

17 Findings wurden dokumentiert (Policy `fail-or-partial`). Keines blockierte die
Produktion. Die vollständigen Finding-Dokumente liegen unter
`audits/2026-07-26T131630-Z-swiss-procurement-mcp/findings/`.

**In 0.2.0 behoben:**

- **ARCH-012** (war fail, medium) — `.github/dependabot.yml` (pip + actions) und
  ein README-Abschnitt „Reifegrad & Updates" mit MCP-Protokoll-/SDK-Update-Policy.
- **ARCH-009** (high) — jedes Tool setzt jetzt `readOnlyHint`, `idempotentHint`
  und `openWorldHint` (gemeinsame `READ_TOOL`-Annotation).
- **SEC-018** (high) — `limit`-Parameter begrenzt (1–100) und Freitext
  längenbegrenzt (`_check_limit` / `_check_text`), mit Tests.
- **SEC-021** (high) — expliziter `_assert_host_allowed`-Guard gegen ein
  `ALLOWED_HOSTS`-frozenset vor jeder Anfrage, plus `docs/network-egress.md`.
- **SEC-019** (critical, strukturell sicher) — Lethal-Trifecta-Bewertung
  schriftlich festgehalten (siehe unten).
- **ARCH-005** (critical, keine Secrets vorhanden) — gitleaks-CI-Workflow
  (`.github/workflows/security.yml`).
- **ARCH-003** (medium) — Such-/Code-/Office-Antworten tragen jetzt `match_type`
  (`exact` / `none`).
- **OPS-003** (high) — explizite Deklaration „Phase 1 — rein lesend" im README.

**In 0.2.0 teilweise adressiert:**

- **OBS-002** (high) — die degraded-Note ist jetzt ein fester, bereinigter String
  (keine rohe Exception / kein Upstream-Body). `mask_error_details=True` wird
  **nicht** gesetzt, da das gepinnte `mcp`-SDK diese Einstellung nicht bietet.
- **OPS-001** (high) — Tests für die drei zuvor ungetesteten Tools und die neuen
  Input-Grenzen ergänzt; die Unit-Tiefe pro Tool liegt noch unter dem strikten
  ≥5-Ziel.

**In 0.3.0 behoben:**

- **ARCH-007** (medium) — neues aggregiertes Tool `search_procurements_detailed`,
  das die Suche ausführt und die Top-*n*-Detaildatensätze parallel abruft
  (`asyncio.gather`) — die Anchor-Query ist so in einem Call beantwortbar.
- **CH-004** (medium) — die Attribution nennt jetzt Quelle, Betreiber und
  Bedingungen und benennt die Nutzungsgrundlage. Eine Open-Data-Lizenz gibt es
  nicht, daher wird keine behauptet; die API-AGB von simap.ch (Version vom
  13. November 2023) erlauben die Weiterverwendung unter Bedingungen und schreiben
  einen Hinweis vor. Beides steht in `ATTRIBUTION`, im README und im `source`-Feld
  jeder Antwort.

**Akzeptiertes Risiko (profilbedingt zurückgestellt):** SCALE-002 (Stateful-LB)
und SEC-009 (Session-Binding) — siehe [Akzeptierte Risiken](#akzeptierte-risiken)
für die Begründung und die Bedingung, unter der die Akzeptanz endet.

ARCH-008 (tools-only), OBS-003 (strukturiertes Logging) und SEC-007
(Container-Sandboxing) standen hier und sind **keine akzeptierten Risiken mehr**
— alle drei wurden geschlossen, in v0.8.0, v0.7.0 respektive v0.6.0.

## Lethal-Trifecta-Bewertung (SEC-019)

Die „Lethal Trifecta" ist die gefährliche Kombination aus (1) Zugriff auf private
Daten, (2) Exposition gegenüber nicht vertrauenswürdigem Inhalt und (3) der
Fähigkeit zur Exfiltration. Dieser Server hat **höchstens einen** der drei Zweige:

| Zweig | Vorhanden? | Begründung |
|---|---|---|
| Zugriff auf private/sensible Daten | **Nein** | Nur öffentliche simap.ch-Publikationen werden gelesen; keine Auth, keine PII, keine benutzerbezogenen Daten |
| Exposition gegenüber nicht vertrauenswürdigem Inhalt | Teilweise | Tool-Resultate enthalten Upstream-Text, den das Modell aufnimmt — aber öffentliche Beschaffungsdaten, kein angreifergewählter privater Inhalt |
| Fähigkeit zur Exfiltration / Aktion | **Nein** | Egress ist auf einen Allow-List-Host (`www.simap.ch`) fixiert; keine Send-/Schreib-/Beliebig-Anfrage-Fähigkeit, alle Tools rein lesend |

Da der Privatdaten- und der Exfiltrations-Zweig beide fehlen, kann sich die
Trifecta nicht schliessen. Neu zu bewerten, falls der Server je Schreibzugriff
erhält, private Daten verarbeitet oder Egress zu beliebigen Hosts erlaubt.

## Akzeptierte Risiken

Die folgenden Kontrollen sind für einen rein lesenden Public-Open-Data-Server
bewusst **out of scope**. Keine hat einen Sicherheits-Impact für dieses Profil.

> Zwei Einträge, die hier standen — Container-Sandboxing und strukturiertes
> Logging — sind **geschlossen** statt akzeptiert, in v0.6.0 respektive v0.7.0.
> Der Server liefert ein gehärtetes Non-Root-Image aus (SEC-007) und
> structlog-basiertes JSON-Logging mit Korrelations-IDs (OBS-003). Sie sind hier
> entfernt statt stehengelassen: eine veraltete Akzeptanz liest sich wie eine
> Entscheidung, ist aber nur ein überholter Absatz.

### Session-zu-Benutzer-Bindung (SEC-009)

**Status:** wie spezifiziert nicht erreichbar. Severity im Katalog: `critical`.

Die Kontrolle verlangt, eine Session-ID kryptografisch an eine **Benutzer-ID aus
dem `sub`-Claim eines validierten OAuth-Tokens** zu binden. Dieser Server hat
keine Authentifizierung — die simap-Leseendpunkte sind öffentlich und
unauthentifiziert — also gibt es keinen `sub`-Claim und nichts, woran eine
Session zu binden wäre. Das ist keine Aufwandsfrage: die Eingabe, welche die
Kontrolle benötigt, existiert nicht.

Kriterium für Kriterium, Stand heute:

| Kriterium | Stand |
|---|---|
| Session-ID-Entropie ≥128 Bit | `uuid4().hex` aus dem SDK — 122 zufällige Bits, knapp zu wenig, und nicht von uns gesetzt |
| Benutzer-ID aus validiertem Token | Unmöglich — kein Identity Provider |
| Session an Benutzer-ID gebunden | Unmöglich — gleicher Grund |
| 401/403 bei Mismatch | Nicht anwendbar — kein Benutzer, der abweichen könnte |
| Explizite TTL | Nicht setzbar: `session_idle_timeout` existiert auf `StreamableHTTPSessionManager`, `MCPServer` reicht es aber weder über `Settings` noch über `streamable_http_app()` durch (gegen `mcp` 2.0.0 erneut geprüft — die Major-Version hat daran nichts geändert) |
| Serverseitige Invalidierung | Ja — `DELETE` auf dem streamable-http-Endpunkt beendet eine Session |

**Was sich geändert hat:** `MCP_STATELESS=1` zusammen mit
`MCP_TRANSPORT=streamable-http` betreibt den Server ganz ohne Session-Tracking.
Das ist die stärkste verfügbare Antwort — Session-Hijacking und
Cross-Session-Zugriff werden strukturell unmöglich statt bloss unwahrscheinlich.
Die Kontrolle besteht damit trotzdem nicht, denn sie verlangt *Bindung*, nicht
*Abwesenheit*. Siehe [`docs/load-balancing.md`](docs/load-balancing.md).

**Sauber schliessen** hiesse, einen OAuth/OIDC-Provider einzuführen. Das ist eine
Produktentscheidung darüber, ob dieser Server überhaupt Benutzer haben soll, und
keine Remediation-Aufgabe.

**Dringend wird das, sobald** der Server eine Authentifizierung, irgendeinen
Per-Benutzer-Zustand oder einen Endpunkt bekommt, dessen Antwort davon abhängt,
wer fragt.

### Stateful Load Balancing (SCALE-002)

**Status:** teilweise adressiert; nicht bestanden. Severity im Katalog: `high`.

Eine frühere Fassung dieses Abschnitts behauptete, die HTTP-Transporte liefen
„zustandslos, eine zweite Instanz würde also keine Sessions brechen". **Das war
falsch.** `stateless_http` ist standardmässig `False`; streamable-http hielt also
sehr wohl Per-Client-Sessions im Prozessspeicher, und zwei Instanzen hinter
einem Round-Robin-Balancer hätten Clients genau so gebrochen, wie die Kontrolle
es beschreibt. Die Korrektur steht hier, statt dass der Satz stillschweigend
verschwindet: eine falsche Beruhigung ist schlimmer als ein offenes Finding.

Was heute existiert — [`docs/load-balancing.md`](docs/load-balancing.md):

- **Stateless-Modus** (`MCP_STATELESS=1`, nur streamable-http), der die Frage der
  Session-Affinität beseitigt, statt sie zu beantworten. Opt-in, weil er
  SSE-Stream-Resumption und serverseitig initiierte Notifications aufgibt.
- **Sticky-Session-Konfigurationen** für nginx und Kubernetes Ingress, auf
  `Mcp-Session-Id` geschlüsselt, samt der Buffering- und Timeout-Einstellungen,
  welche die langlebigen Transporte brauchen.

Der ehrliche Teil: **Affinität verhindert Fehlleitung, nicht Verlust.** Stirbt
die Instanz, welche die Session hält, stirbt die Session mit ihr; ein korrekter
Client initialisiert dann neu. Ein Session-Manager mit geteiltem Zustand
existiert nicht und würde einen externen Store voraussetzen.

**Dringend wird das, sobald** der Server multi-instance hinter einem Load
Balancer läuft **und** Session-Zustand hält — also ohne `MCP_STATELESS`.

### Rate-Limiting / Quota

**Status:** akzeptiertes Risiko.
simap.ch ist ein öffentlicher Dienst ohne Pro-Key-Quota; der Server setzt auf
Retry-with-Backoff (2s / 4s / 8s, 4xx ausser 429 werden nicht wiederholt) und
einen kurzlebigen Cache statt auf clientseitiges Rate-Limiting.

## Re-Evaluierungs-Auslöser

Diese Akzeptanzen sollten neu bewertet werden, falls der Server jemals:

- **Schreib**-Funktionalität erhält oder beginnt, **PII** zu verarbeiten, oder
- Tools **dynamisch** / aus entfernten Quellen registriert, oder
- auf ein **Cloud-/SSE**-Deployment verschoben wird (dann werden strukturiertes
  Logging, Container-Sandboxing und die Netzwerk-Binding-Checks relevant), oder
- hinter einem gemeinsamen MCP-Gateway aggregiert wird (dann Tool-Allow-Listing
  und Poisoning-Erkennung auf Gateway-Ebene umsetzen).
