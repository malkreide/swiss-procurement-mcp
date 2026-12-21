# CLAUDE.md

## Teil 1 — Portfolio-Konventionen

### Vor der Arbeit

Klon-Aktualität prüfen — Standard-Branch ermitteln, nicht `main` annehmen:

```bash
B=$(git ls-remote --symref origin HEAD | sed -n 's|^ref: refs/heads/\([^[:space:]]*\).*|\1|p')
git fetch origin "${B:?Standard-Branch nicht ermittelbar}" &&
  git rev-list --count HEAD..FETCH_HEAD
```

Drei Server im Portfolio heissen ihren Standard-Branch `master`
(`openlex-mcp`, `swiss-courts-mcp`, `swisstopo-mcp`); dort scheitert ein fest
verdrahtetes `origin/main` mit «couldn't find remote ref main». Wer das für ein
Netzproblem hält, arbeitet weiter auf genau dem veralteten Klon, vor dem dieser
Absatz warnt. Den `:?`-Schutz nicht weglassen: Bei leerem `B` fetcht git still
den Remote-HEAD und endet mit 0.

Ein veralteter Klon erzeugt eine rote CI, deren Ursache nicht im Diff steht.
Am 3.8.2026 zweimal passiert — beide Male fehlten genau die Commits, die
das Gate einführten, an dem der Branch scheiterte.

Gates lokal fahren, mit der GEPINNTEN ruff-Version aus der CI. Eine andere
Version meldet Abweichungen, die niemand verursacht hat.

### Tests

Gegenprobe ist Pflicht. Ein Test, der grün bleibt, wenn man die
Implementierung entfernt, prüft nichts. Jede neue Zusicherung einzeln
neutralisieren und zeigen, dass genau die zugehörigen Tests fallen.

Zwei Fallen, die beide grün blieben:

- Eine Fake-Uhr, die nur beim Schlafen vorrückt, kann eine Zusicherung über
  echte Zeit nicht widerlegen.
- `monkeypatch.setattr(modul.asyncio, "sleep", ...)` greift ins Modul
  `asyncio` selbst und entschärft die Mechanik im ganzen Prozess. Patche
  einen Modul-Alias (`_sleep = asyncio.sleep`), nicht das fremde Modul.

Handgeschriebene Fixtures kodieren die Annahme des Autors und können sie
nicht widerlegen. Mindestens eine aufgezeichnete Antwort pro externem
Endpunkt, mit Aufnahmedatum.

### Wenn etwas rot ist

Roter Live-Test: erst die Quelle abfragen, dann einordnen. Nicht aus der
Fehlermeldung schliessen. Am 3.8.2026 hiess "nicht gefunden" nicht, dass der
Datensatz weg war, sondern dass die Quelle die Schreibweise ihrer Kopfzeile
gewechselt hatte — vier von sechs Datensätzen produktiv kaputt, alle
Unit-Tests grün.

**Ein 4xx ist kein Nein.** Am 29.8.2026 antwortete `past-publications` in
`swiss-procurement-mcp` auf jede Publikation mit Losen mit HTTP 400. Daraus war
geschlossen worden, die Quelle verweigere diese Auskunft; der Befund stand
datiert im Fixture-Nachweis, ein Test bestätigte ihn, alles blieb grün. Die
Spec desselben Endpunkts führt einen als *optional* deklarierten Parameter
`lotId` — für Publikationen mit Losen ist er Pflicht. Mit ihm antwortet
dieselbe Publikation mit 200. Ein Projekt trug sieben Vorgängerpublikationen,
die der Server als «Quelle nicht erreichbar» wegwarf.

Drei Handgriffe daraus:

- **Die Parameterliste der Spec durchgehen, bevor ein Statuscode eingeordnet
  wird.** «Optional» heisst dort oft «optional für die Mehrheit».
- **Einer deterministischen Absage keinen Wiederholungsrat geben.** «Nicht
  erreichbar, bitte später erneut» ist bei einem 400 falsch und liest sich für
  das Modell wie eine Störung. Den Status mitführen und den fehlenden
  Parameter benennen — den Status, nicht den Antwortkörper.
- **Beide Antworten aufzeichnen, mit und ohne den Parameter.** Eine
  Aufzeichnung nur des Fehlschlags kann nicht zeigen, dass er vermeidbar war;
  dass nur der 400er aufgezeichnet war, ist der Grund, warum der falsche
  Befund nicht auffiel.

**Die Korrektur griff dann selbst zu weit.** Aus «`lotId` fehlt» wurde
stillschweigend «mit `lotId` antwortet die Publikation». Für die *Publikation*
stimmt das; für jedes einzelne *Los* nicht. `past-publications` führt die
Historie je Los, und ein Los ohne eigene Vorgängerpublikation antwortet 404 —
nicht 200 mit leerer Liste. Publikation 32705-42 trägt 39 Lose, von denen
genau eines antwortet. Daran lief die Live-Suite am 5.9.2026 rot.

Zwei Dinge daraus, und das zweite wiegt schwerer:

- **Die Gegenprobe zur Gegenprobe.** Vier Publikationen belegten den
  `lotId`-Befund, und alle vier antworteten — mit `lots[0]`. Gemessen war
  damit «mindestens ein Los antwortet», aufgeschrieben «Lose antworten».
  Wer einen Fehlschluss korrigiert, prüft, ob die Korrektur mehr behauptet
  als die Messung.
- **Ein 404 ist auch dann kein Nein, wenn er stimmt.** Der Server verpackte
  ihn in «unreachable … please retry shortly» — denselben Wiederholungsrat,
  gegen den der Absatz oben geschrieben ist, nur eine Statusklasse weiter.
  Die Quelle liefert denselben Körper für ein echtes Los ohne Historie und
  für eine erfundene Id; sie trennt die Fälle nicht, also darf die Antwort
  es auch nicht. «Nicht entscheidbar» ist eine Auskunft, «keine Vorgänger»
  wäre erfunden.

**Und ein 403 ist gar keine Auskunft.** Am 29.8.2026 sollten für 42 Repos die
Dependabot-Labels nachgemessen werden. Alle 13 Abfragen des ersten Stapels
kamen zurück als:

```
Failed to find label: API rate limit already exceeded for user ID 8864492.
```

Der gefährliche Teil steht vorn: Das Werkzeug verpackt eine Sperre als
Fund-Fehlschlag. Wer die Zeile überfliegt oder nur auf ein leeres Ergebnis
prüft, zählt 39 Repos als «Label fehlt» und hat seine eigene Erschöpfung
gemessen. Das Limit hängt am Konto, nicht am Repo — derselbe Vormittag hatte
es mit 42 eröffneten und 42 gemergten PRs verbraucht.

Das ist der Absatz darüber, andersherum gelesen: dort war ein 400 eine echte,
wiederholbare Antwort und galt als Störung; hier ist eine Störung als Antwort
verpackt. Entscheidend ist nie der Statuscode, sondern ob die Quelle überhaupt
geantwortet hat.

- **Positivkontrolle im selben Repo.** Ein «nicht gefunden» wird erst dadurch
  zur Messung, dass eine gleichzeitige Abfrage etwas findet.
- **Die Messung entlang der Sperre teilen.** `raw.githubusercontent.com` ist
  ein CDN und nicht die REST-API. Um 11:19:27 UTC lieferte es für
  `register-mcp` HTTP 200, während die Label-Abfrage desselben Repos in
  derselben Minute die Sperre meldete. Alle 42 `dependabot.yml` kamen so
  durch, während die Label-Hälfte stand.
- **Am Token vorbei geht es nicht.** Beide Umwege enden am Agent-Proxy, und
  jeder mit einer eigenen irreführenden Begründung. `api.github.com` ohne
  Zugangsdaten:

  ```
  GitHub access is not enabled for this session. An org admin must connect
  the Claude GitHub App for this organization.
  ```

  Das ist keine Aussage über die Organisation, sondern das, was ohne Token
  kommt. Wer ihr folgt, sucht einen Admin für ein Problem, das keiner hat.
  Die HTML-Seite `github.com/<owner>/<repo>/labels` fällt ebenfalls, aber
  anders:

  ```
  This GitHub API path is not available: sessions are bound to their
  configured repositories. Use repository-scoped endpoints
  (repos/{owner}/{repo}/...).
  ```

  Der Proxy behandelt also auch `github.com` als API-Pfad; die zweite Meldung
  klingt nach einem Scope-Problem und ist doch nur dieselbe Sackgasse. Den
  Token aus der Umgebung in einen curl-Header zu setzen, blockiert der
  Klassifikator. Ob es überhaupt hülfe, ist offen: die Sperre nennt ein
  Nutzerkonto, und ob der Token zu diesem gehört, wurde nie geprüft.
- **Die Sperre gilt nicht dem Dienst, sondern dem Zugangspfad.** Unmittelbar
  nachdem eine Abfrage der Checks eines PR sauber durchlief, meldete die
  Label-Abfrage weiter die Sperre. Von einem blockierten Werkzeug also nicht
  auf «GitHub ist zu» schliessen — und umgekehrt eine gelungene Abfrage nicht
  als Entwarnung für die gesperrte nehmen.

Wann die Sperre fällt, geben diese Beobachtungen nicht her. Die Meldung nennt
keinen Zeitpunkt, und die `X-RateLimit`-Kopfzeilen sind hinter dem Proxy nicht
zu sehen. Belegt sind drei gesperrte Zeitpunkte — 11:14, 11:16 und 11:19 UTC.
Wer daraus eine Dauer macht, hat sie erfunden.

**Dieselbe Falle bei einer Konfigurationsoption: die Vorgabe lesen, bevor man
einen Schlüssel für wirkungslos hält.** Am 29.8.2026 fielen die
`labels:`-Zeilen aus den `dependabot.yml` des Portfolios, begründet mit
«Dependabot legt Labels nicht an». Eine Messung danach zeigte, dass
`dependencies` in 36 von 42 Repos sehr wohl existiert, 35 davon mit GitHubs
Standardbeschreibung. Das las sich zuerst wie ein Beleg, dass die Aktion
falsch war.

Die Optionsreferenz kehrt es um:

```
Dependabot creates these default labels automatically, as necessary in
your repository.

If you define more than one package manager, an additional label for the
ecosystem or language is added to each pull request.

The labels specified are used instead of the default labels.
```

Ohne `labels:` vergibt Dependabot also `dependencies` — und, sobald mehr als
ein Paketmanager deklariert ist, zusätzlich ein Ökosystem-Label — und legt sie
selbst an; eine eigene Liste **ersetzt** diesen Satz, und «if any of these
labels is not defined in the repository, it is ignored». Die Zeile war nicht
wirkungslos — sie tauschte einen sich selbst pflegenden Vorgabesatz gegen eine
starre Liste.

**Die Bedingung nicht weglassen.** Bei nur einem Paketmanager steht das
Ökosystem-Label gar nicht zu; wer es dort trotzdem erwartet, schreibt genau
den Fehlbefund auf, gegen den dieser Abschnitt geschrieben ist — der Abschnitt
liefe an sich selbst vorbei. Im Portfolio deklariert jede `dependabot.yml`
zwei (`pip` und `github-actions`), die Bedingung ist hier also überall
erfüllt; anderswo nicht unbedingt. Aufgefallen ist die fehlende Bedingung
nicht beim Schreiben, sondern durch einen Codex-Review auf
`swiss-environment-mcp` PR #113 — vierzehn Sekunden vor dem Merge desselben
PR.

Was das kostet, ist an `openlex-mcp` gemessen: zwei Ökosysteme deklariert,
also stünden `dependencies` **und** ein Ökosystem-Label zu; vorhanden ist nur
das erste, `github-actions` und `github_actions` fehlen beide (Kontrolle `bug`
vorhanden). `register-mcp` ist die Gegenprobe: dort existieren alle vier
deklarierten Namen mit handgeschriebener Beschreibung, die Liste ist gewollt
und vollständig.

**Dreimal falsch eingeordnet, in drei Richtungen.** Erst die Zeile für bloss
wirkungslos gehalten. Dann die gefundenen Labels für einen Widerspruch. Dann,
auf denselben Fund gestützt, einen richtigen PR geschlossen mit dem Argument,
das Label existiere ja — obwohl es existiert, *weil* die Vorgabe es anlegt.
Der dritte Fehler ist der teuerste, weil er wie eine Messung aussah.

Was die Messung **nicht** hergibt: wer die 36 Labels angelegt hat. Die
Referenz sagt, Dependabot tue es; die Objekt-IDs liegen aber so dicht
beieinander, dass sie eher aus einem Stapellauf stammen. Beides passt zum
Befund, keines ist belegt — die Herkunft blieb ungemessen.

Beim Aufräumen gilt deshalb dieselbe Frage wie bei `lotId`: Was ist die
*Vorgabe*, wenn man das Ding weglässt — nicht bloss, ob der aktuelle Wert
etwas bewirkt.

**`results[0]` ist nur so verlässlich wie die Zusicherung danach.** Pinnt die
Abfrage einen bekannten Datensatz, ist der erste Treffer eine Drift-Wache und
in Ordnung. Hängt die Zusicherung dagegen davon ab, *welche* Variante die
Quelle heute zuoberst hat, prüft der Test den Tag: am 25.8.2026 rot, weil die
neueste Zürcher Publikation zufällig Lose hatte, am 26.8. grün, ohne dass sich
etwas geändert hätte. Den Fall gezielt wählen und beide Zweige fahren.

**Und die Ebene darunter zählt mit.** Derselbe Test war gegen `results[0]`
gehärtet und fiel am 5.9.2026 trotzdem — die Annahme war nach `lots[0]`
gewandert und dort unbemerkt geblieben. Eine Härtung gilt für den Index, den
sie anfasst, nicht für die Datei.

**Was ein Mapper verwirft, muss er zählen.** `_to_lots` überspringt ein Los
ohne `lotId` — richtig, denn die Id ist der einzige Griff, den der
Historie-Endpunkt annimmt. Still zu sein war es nicht: Im gemappten Modell
fehlt das Los danach einfach, und von aussen ist ein Teilverlust nicht von
einer Publikation mit weniger Losen zu unterscheiden. Keine Prüfung konnte das
sehen — die Fixture-Tests vergleichen die gemappte Liste mit der Aufzeichnung
und fangen damit eine Regression des Mappers, aber nicht die Quelle, die
anfängt, solche Datensätze zu liefern; dann stimmen Aufzeichnung und Mapper
weiter überein und sind beide unvollständig. Die Live-Suite sah ohnehin nur die
gemappte Seite.

Ein Zähler in der Antwort ist die fehlende Spur, und er ist zugleich das, was
die Live-Suite messen kann. Die Regel ist nicht auf Lose beschränkt: Jedes
`continue` in einem Mapper wirft etwas weg, und was weggeworfen wird, ohne
gezählt zu werden, ist hinterher nicht von «gab es nicht» zu unterscheiden.

PR ohne jeden Check ist selten ein Repo ohne CI, meistens ein
Merge-Konflikt: GitHub berechnet dafür keinen Merge-Commit und startet nichts.

**Bei einem blockierten PR nennt der Merge-Versuch den Blocker, jede Ableitung
rät.** `mergeable_state: blocked` bei grüner CI heisst: ein required Kontext
fehlt oder steht nicht auf grün. Welcher, sagt die Einstellung — und die sperrt
der Agent-Proxy mit HTTP 403, ein MCP-Werkzeug dafür gibt es nicht. Der Ausweg
ist nicht Indizienarbeit, sondern ein Merge-Versuch über die API:

```
PUT /repos/<owner>/<repo>/pulls/<n>/merge
405 Required status check "Codex hat diesen Head geprueft" is expected.
```

Der Name steht dort wörtlich so, wie er in der Branch Protection eingetragen
ist. Scheitert der Versuch, kostet er nichts.

Am 24./25.9.2026 über drei Repos vermessen, nachdem ein Gate-Workflow entfernt
worden war und seinen required Kontext ohne Berichterstatter zurückliess:

| Repo | eingetragener Kontext | Art |
|---|---|---|
| `register-mcp` | `Codex hat den PR angesehen` | Check-Run |
| `srgssr-mcp` | `review-abgeschlossen` | Check-Run |
| `fedlex-mcp` | `Codex hat diesen Head geprueft` | Check-Run |

**Warum Ableiten hier systematisch fehlgeht.** GitHub nimmt als Check-Run-Name
den **Job**-Namen, nicht den des Workflows. Zwei der drei Kontexte enthalten die
Zeichenfolge «codex-gate» nicht, obwohl sie aus `codex-gate.yml` stammen; wer in
den Einstellungen danach sucht, findet nichts und hält die Regel für abwesend.
Trug der Job kein `name:`, nimmt GitHub die Job-ID — daher `review-abgeschlossen`.

Zwei Fehlschlüsse sind dabei belegt, beide aus **einer** Beobachtung gezogen:

- Aus einem Commit-Status auf den required Kontext geschlossen. In `fedlex-mcp`
  stand der Status `codex-gate` auf dem Head auf `success` und blockierte
  nichts, während der fehlende Check-Run den Merge hielt. Am Kontroll-PR waren
  beide rot — dort ist nicht zu unterscheiden, welcher von beiden eingetragen
  ist. Genommen wurde der auffälligere.
- Aus einer Check-Run-Liste auf den required Kontext geschlossen. Die Liste
  zeigt, was **berichtet** wurde; eingetragen sein kann ein Name, der gerade
  gar nicht erscheint. Genau das ist der Fall, um den es geht.

**Ein Vorbehalt, der zur Methode gehört:** Die Absage nennt immer nur den
**ersten** fehlenden Kontext. Ist ein zweiter eingetragen, zeigt ihn erst der
nächste Versuch. Nach jeder Änderung an der Einstellung also erneut versuchen,
bis der Merge durchgeht oder ein neuer Name fällt.

Die Kosten der Ableitung sind gemessen: ein Arbeitstag, an dem der PR-Text den
falschen Namen trug und in den Einstellungen nach einer Zeichenfolge gesucht
wurde, die dort nicht steht.

### Wenn zwei Agenten dasselbe tun

Vor dem Anlegen eines Branches mit vorgegebenem Namen prüfen, ob es ihn schon
gibt:

```bash
git ls-remote --heads origin claude/<name> | wc -l
```

Steht dort `1`, arbeitet jemand anderes daran — mit Schreibrecht auf denselben
Ref.

Ein PR mit leerem Diff wird geschlossen, nicht gemergt. Der Test ist
`get_files` auf dem PR: kommt `[]` zurück, ändert er nichts. Ein grüner Check
sagt dazu nichts — die CI prüft den Head, nicht die Differenz zur Basis.

Am 21.8.2026 liefen zwei Sessions dieselbe Aufgabe über 45 Repos, auf den
Branches `claude/codex-review-audit-templates-9sn6mx` und
`claude/codex-review-audit-7ioh56`. Wo die eine zuerst nach `main` kam, wurde
`main` in den Branch der anderen gemergt und der add/add-Konflikt zugunsten
von `main` aufgelöst. Übrig blieben 14 PRs, die durch sämtliche Gates grün
liefen und nichts enthielten; sie wurden gemergt und hinterliessen leere
Merge-Commits. Mit den zwei Folge-PRs, die aus demselben Grund gegenstandslos
waren, waren 16 der 59 PRs jenes Tages reine Reibung.

Dieselbe Klasse wie der handgeschriebene Stub, der denselben Feldnamen annahm
wie der Code: Nichts ist rot, weil nichts geprüft wird, worauf es ankommt.

## Teil 2 — Dieses Repo

**ruff: eine Quelle.** Der Pin steht im `dev`-Extra von `pyproject.toml` und
sonst nirgends — auch nicht hier: **diese Datei nennt die Version bewusst
nicht.** Die CI hat keinen eigenen Pin-Schritt, der Install über `ci.yml`
genügt, lokal wie dort. Eine `.pre-commit-config.yaml` gibt es nicht; wenn eine
dazukommt, muss sie dieselbe Version aus `pyproject.toml` beziehen und keine
zweite nennen.

Bis zum 30.8.2026 stand die Version hier ausgeschrieben — und war nach einem
Dependabot-Bump still falsch, unter der Überschrift «eine Quelle». Kein Gate
merkte es: `check_ruff_pin.py` liest `pyproject.toml`, nicht die Prosa, und
nennt jene im eigenen Docstring die «einzige Quelle». Eine ausgeschriebene
Version in dieser Datei ist deshalb keine Bequemlichkeit, sondern die zweite
Quelle. `tests/test_ruff_pin_doc.py` fängt sie ab.

Vor dem Lauf `ruff --version` prüfen: ein älteres ruff früher im `PATH`
schlägt den Pin, ohne dass der Install etwas meldet.

**Gates, wörtlich aus `ci.yml`** (Matrix: Python 3.11 / 3.12 / 3.13 / 3.14):

```
python -m py_compile src/swiss_procurement_mcp/server.py src/swiss_procurement_mcp/client.py
python -c "from swiss_procurement_mcp.server import mcp; print('Import OK')"
pytest -m "not live" -v
python scripts/check_version_sync.py
python scripts/check_ruff_pin.py
python scripts/check_release_drift.py
ruff check src/ tests/ scripts/
ruff format --check src/ tests/ scripts/
pytest tests/ -m live -v --junitxml=live-report.xml 2>&1 | tee live-output.txt
```

Syntax-Prüfung und Import-Test fehlten hier, obwohl der Block «wörtlich»
heisst — sie stehen in `ci.yml` vor den Unit-Tests. Die letzte Zeile ist
kein PR-Gate: sie gehört dem geplanten Live-Lauf.

**Die vier Jobs sind ungleich zugeschnitten.** `test` fährt die Matrix
3.11/3.12/3.13/3.14, `lint` läuft ohne Matrix auf **3.11**, ebenso `live` und
`release-lag`. Ein `fail-fast: false` steht nicht da: Fällt eine Zelle, bricht
GitHub die anderen ab — sie stehen dann auf «cancelled», nicht auf grün.

**Python 3.10 ist gestrichen** (Dezember 2026; Nummer und Anlass im
CHANGELOG). Ein `mcp`-Release vom 18.12.2026 setzte Python ≥ 3.11 voraus, und
ohne Lockfile in der CI löste die 3.10-Zelle danach weiter die ältere
`mcp`-Linie auf, die übrigen die neue — die Matrix testete zwei verschiedene
SDKs, und ein Test mit einem festen Fehlercode wurde in einer Zelle rot. Die
Untergrenze in `pyproject.toml` schliesst das seither aus. Die
`tomllib`-Ersatzpfade in `check_version_sync.py`, `check_ruff_pin.py` und
`check_release_drift.py` bleiben trotzdem: Die Skripte werden im Portfolio
geteilt, und Schwester-Repos fahren 3.10 noch.

**Die Matrix reicht bis zum neuesten stabilen Feld (3.14).** Eine neue
Zelle ist nicht automatisch Pflicht: Die Branch-Regel für `main` führt jeden
Matrix-Kontext einzeln mit Namen (`test (3.14)` usw.). Wer die Matrix ändert,
pflegt diese Liste im selben Zug — fällt ein Name weg, blockiert er jeden PR;
kommt einer dazu, ohne eingetragen zu werden, gatet er nichts.

**Ein vierter Job gatet mit: `docker`** («Docker build», `needs: [test]`). Er
stand in keiner Liste. Sein `permissions`-Block hebt `actions: write` an, weil
der GHA-Cache-Backend das braucht — ein rotes `test` heisst hier ausserdem,
dass `docker` gar nie lief.

**`scripts/` liegt seit diesem Commit im ruff-Scope.** Die drei Dateien dort
— `check_version_sync.py`, `classify_live_run.py`, `record_fixtures.py` —
bestanden ruff schon vorher, der erste Lauf war also grün. Das ist kein
Argument gegen die Erweiterung, sondern der Grund, warum die Lücke so lange
offenblieb: sie biss noch nicht. `check_version_sync.py` ist selbst ein Gate,
`record_fixtures.py` erzeugt die Fixtures der Unit-Tests, und
`classify_live_run.py` entscheidet über die Einordnung eines Live-Laufs.

Seither ist `check_ruff_pin.py` dazugekommen — vier Dateien, gleicher Scope.
Und dann `check_release_drift.py` — fünf. Und `check_release_lag.py` — sechs.

**`check_release_drift.py` braucht Tags, und `lint` holt sie deshalb.** Der
Job checkt mit `fetch-depth: 0` aus, als einziger. Ohne das sähe der Check
keinen Tag, hielte jede Version für unveröffentlicht und wäre grün — er bricht
bei einem flachen Checkout deshalb ab, statt zu bestehen. Wer ihn in einen
anderen Job verschiebt, nimmt `fetch-depth: 0` mit.

Anlass: Vom 7.8. bis 27.9.2026 deklarierte `main` weiter die Version des
letzten Tags, während sich das Artefakt seit diesem Tag um +516/−23 Zeilen
unter `src/` verändert hatte. `check_version_sync.py` blieb grün, weil er die Kopien der Nummer
untereinander vergleicht und nicht mit dem Tag. Konsistente Kopien belegen
nicht, dass die Nummer zum Artefakt passt.

**Die Folge für den Alltag:** Der erste PR nach einem Release, der `src/` oder
eine Laufzeit-Abhängigkeit ändert, wird rot, bis er die Version anhebt. Das
ist gewollt — welche Nummer, entscheidet der Inhalt; dass es eine andere sein
muss, entscheidet der Check. Das betrifft auch Dependabot-PRs auf
`dependencies`; das `dev`-Extra zählt nicht.

**Den Rückstand misst ein nächtlicher Job, `release-lag`.** Der Drift-Check
ist nach dem ersten Versionssprung grün, egal wie lange das nächste Release
dauert — vom 7.8. bis 27.9.2026 waren es 51 Tage, und in der publizierten
Version war `get_publication_history` für losbasierte Beschaffungen die ganze
Zeit defekt. `check_release_lag.py` zählt ab dem Merge der ersten
ausgelieferten Änderung seit dem neuesten von HEAD aus erreichbaren
Versions-Tag; ab 14 Tagen (`RELEASE_LAG_DAYS`, eine Setzung, keine Messung)
eröffnet der Job ein Issue mit Label `release`, ersetzt nachts dessen Text
statt zu kommentieren und schliesst es, sobald kein Rückstand mehr über der
Schwelle liegt.

Rot wird der Job **nur** bei `unknown`, nicht beim Befund. Ein Befund steht im
Issue; ein nächtlicher Lauf, der wochenlang aus einem Grund rot ist, der
nichts mit dem Code zu tun hat, gewöhnt einen an Rot. Wie `live` läuft er nur
auf `schedule` und `workflow_dispatch` — Änderungen am Job wirken also erst
nach dem Merge.

**Live-Tests: geplanter Workflow vorhanden.** `.github/workflows/ci.yml`,
`cron: "23 3 * * *"` plus `workflow_dispatch`. Die Live-Suite ist also nicht bloss
per `-m "not live"` ausgeschlossen — DRIFT-005 ist hier erfüllt. `schedule`
greift nur auf dem Default-Branch (`main`): Änderungen am Workflow wirken erst
nach dem Merge, vorher von Hand per `workflow_dispatch`.

**Ein fünftes Gate steht ausserhalb `ci.yml`.**
`.github/workflows/security.yml` hängt am selben PR-Trigger: gitleaks über die
ganze Historie (`fetch-depth: 0`). Wer nur `ci.yml` liest, hält den PR für
vollständig geprüft.

**Beide Workflows gaten nur `pull_request: branches: [main]`.** Ein PR mit
einer anderen Basis bekommt keinen einzigen Check — der `push`-Trigger nennt
zusätzlich `develop`, der `pull_request`-Trigger nicht. Das ist der zweite
Fall der Teil-1-Regel «PR ohne jeden Check»: nicht immer ein Merge-Konflikt,
hier eine Basis ausserhalb des Triggers.
