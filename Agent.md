# Agent.md – FitApp

Regeln für alle Claude-Instanzen in diesem Repository. Zwei Instanzen (A und B, je ein Claude-Abo) arbeiten parallel.
`CLAUDE.md` bindet diese Datei ein, damit Claude Code sie beim Start liest.

## Zuständigkeit

**Zuständig: Instanz B.** Instanz A ist hier Gast und ändert nur etwas, wenn der Nutzer es ausdrücklich beauftragt.

Welche Instanz du bist, steht in deiner persönlichen `~/.claude/CLAUDE.md`. Steht dort nichts, frage den Nutzer, bevor du etwas änderst.
Die Zuständigkeit ändert nur der Nutzer; dann wird dieser Abschnitt angepasst.

## Ablauf mit Git

`main` auf GitHub ist immer der neueste geprüfte Stand. Jede Instanz arbeitet in einem eigenen Klon, nie beide im selben Ordner.

**Vor der Arbeit**

1. `git status`: Bei unerwarteten Änderungen den Nutzer fragen, nichts verwerfen.
2. `git switch main`, `git fetch --prune`, `git pull --ff-only`.
3. `git branch -r`: Ein Branch `a/…` oder `b/…` ist eine laufende Aufgabe dieser Instanz. Die Aufgabe der anderen nicht anfassen.

**Während der Arbeit**

- Zuständige Instanz: fertige, geprüfte Schritte direkt auf `main`. Unfertiges am Ende der Sitzung auf einen Branch.
- Gast: immer Branch und Pull Request, nie direkt auf `main`. Die zuständige Instanz führt zusammen.
- Branchname: Instanz, Nummer, Stichwort, zum Beispiel `b/I-062-kamera`. Gleich zu Beginn pushen, das meldet die Aufgabe an.

**Nach jedem fertigen Schritt**

1. Prüfungen (unten) bestehen.
2. `git fetch`; gibt es neue Commits, `git pull --rebase` und erneut prüfen.
3. `git push`. Keine Sitzung endet mit ungepushten Commits. Geht das Pushen nicht, dem Nutzer sagen.

**Nie:** Force-Push auf `main`, Tags verschieben, fremde Branches ändern, einen Konflikt durch Verwerfen der anderen Seite lösen.
Neue Versionen und Tags vergibt nur die zuständige Instanz, und nur auf Auftrag des Nutzers.

## Prüfungen

```bash
flutter pub get
flutter test
```

Was nur am Gerät prüfbar ist, steht in `docs/MANUELLE-TESTS.md`. Bis dahin lautet der Status „Umgesetzt, ungetestet“.

## Aufgaben

- Ideen mit Status: `docs/IDEENSPEICHER.md` (I-…). Anforderungen: `docs/LASTENHEFT.md`. Aufbau: `docs/ARCHITEKTUR.md`.
- In Arbeit ist I-062 (Wiederholungen per Kamera zählen). Für I-014 (Windows und Linux) steht der Bau aus, siehe `docs/DESKTOP.md`.
- Neue Ideen erst bauen, wenn der Nutzer sie freigibt.

## Konfliktgefahr

- Datenbank: Jede neue Fassung in `lib/data/database.dart` braucht eine Migration. Nie zwei Branches mit neuer Fassung zugleich.
- `lib/programs/builtin_exercises.dart` wird erzeugt: `tools/uebungen.json` ändern, dann `tools/uebungen_erzeugen.py` ausführen.
- I-, A- und G-Nummern werden nie neu vergeben. Vorher den neuesten `main` holen, neue Nummern gleich pushen.
- Bei einer Version müssen `pubspec.yaml`, `CHANGELOG.md` und Tag zusammenpassen.

## Öffentliches Repository

Alles hier ist weltweit lesbar, auch die Historie.

- Keine Schlüssel, Zugangsdaten, Firmendaten, privaten Daten oder lokalen Pfade; andere, private Projekte nicht erwähnen.
- Vor dem ersten Commit `git config user.email` prüfen: Hierher gehört die Noreply-Adresse von GitHub. Nur für dieses Repository setzen, nicht mit `--global`.
