<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Starting-SiCE)

```
sice [options] [command [arguments]]
```

Ohne Befehl wartet SiCE still auf die erste Eingabezeile: `uci` startet das UCI-Protokoll (für
Oberflächen), `xboard` das XBoard-Protokoll (siehe [XBoard-Protokoll](https://github.com/silitho/SiCE/wiki/XBoard-Protokoll)); jeder
andere Befehl startet den Konsolenmodus.

| Option | Wirkung |
| :-- | :-- |
| `-h`, `--help` | Gibt die Aufrufhilfe aus und beendet sich (Code 0). |
| `-v`, `--version` | Gibt `SiCE <version>` aus und beendet sich (Code 0). |
| `--hash <MB>` | Setzt `Hash`. |
| `--threads <n>` | Setzt `Threads`. |
| `--profile <file>` | Lädt ein Persönlichkeitsprofil, wie `PersonalityFile`. |
| `--book <file>` | Setzt `MainBookFile` und `OwnBook` = true. |
| `--syzygy <path>` | Setzt `SyzygyPath`. |
| `--option "<name>=<value>"` | Setzt eine beliebige UCI-Option (Groß- und Kleinschreibung im Namen egal, Leerzeichen erlaubt, z. B. `--option "Move Overhead=100"`). Mehrfach möglich. Für einen Knopf: `--option "Clear Hash"`. |
| `--config <file>` | Liest diese Startdatei statt `sice.ini` / `~/.sice.ini` (siehe [Startdatei](https://github.com/silitho/SiCE/wiki/SiCE-starten#startdatei-siceini)). Ist sie nicht lesbar, endet SiCE mit Code 2. |
| `--no-ini` | Liest die Startdatei nicht (siehe [Startdatei](https://github.com/silitho/SiCE/wiki/SiCE-starten#startdatei-siceini)). |

| Befehl | Wirkung |
| :-- | :-- |
| `sice bench [depth]` | Benchmark: durchsucht 34 feste Stellungen bis zur angegebenen Tiefe (Standard 13), gibt `Nodes:`, `NPS:`, `Time:` aus und beendet sich. |
| `sice speedtest [seconds]` | Knoten pro Sekunde mit 1 Thread und mit allen Threads, siehe [Geschwindigkeitstest](https://github.com/silitho/SiCE/wiki/Geschwindigkeitstest). Exit-Code 2 bei falschen Argumenten. |
| `sice perft <depth> [FEN]` | Zählt die Blattknoten des Baums der legalen Züge (Prüfung des Zuggenerators). Endet mit `Nodes: <n>`. |
| `sice divide <depth> [FEN]` | Wie `perft`, dazu eine Zeile `<move>: <n>` je Wurzelzug. |
| `sice eval [FEN]` | Statische Bewertung nach Termen (siehe [Der Befehl `eval`](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV#der-befehl-eval)); ohne FEN die Grundstellung. |
| `sice explain [FEN]` | Die Stellung in Worten (siehe [Der Befehl `explain`](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV#der-befehl-explain)); ohne FEN die Grundstellung. |
| `sice makebook <pgn> <bin> [plies <n>] [min <n>] [side white\|black\|both] [player <name>]` | Baut ein Polyglot-Buch aus PGN-Partien, siehe [Ein Buch aus PGN bauen](https://github.com/silitho/SiCE/wiki/Eröffnungsbuch#ein-buch-aus-pgn-bauen). Exit-Code 1, wenn nichts gebaut werden konnte, 2 bei ungültigen Argumenten. |
| `sice annotate <pgn> <out> [time <ms>] [margin <cp>]` | Kommentiert die Partien einer PGN-Datei, siehe [Analyse und Kommentierung](https://github.com/silitho/SiCE/wiki/Konsolenmodus#analyse-und-kommentierung). Exit-Code 1, wenn nichts kommentiert werden konnte, 2 bei ungültigen Argumenten. |
| `sice puzzles <pgn> <out> [time <ms>] [margin <cp>]` | Schreibt Übungsstellungen aus den Partien einer PGN-Datei als EPD, siehe [Aufgaben aus deinen Partien](https://github.com/silitho/SiCE/wiki/Konsolenmodus#aufgaben-aus-deinen-partien). Exit-Code 1, wenn keine Partie verwendbar war, 2 bei ungültigen Argumenten. |
| `sice datagen <out> <games> [depth <n>] [random <plies>] [seed <n>] [threads <n>]` | Trainingsdaten aus Selbstspiel für den Tuner, siehe [Trainingsdaten aus Selbstspiel](https://github.com/silitho/SiCE/wiki/Tuner-DE#trainingsdaten-aus-selbstspiel). |
| `sice checkprofile <file>` | Prüft ein Persönlichkeitsprofil, ohne es zu laden, siehe [Persönlichkeitsprofile](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile). Exit-Code 0 ohne Probleme, sonst 1. |
| `sice fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` | Stil-Fingerabdruck eines Profils aus Selbstspiel, siehe [Persönlichkeitsprofile](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile). Exit-Code 0, 1 wenn das Profil fehlt, 2 bei falschen Argumenten. |
| `sice playerstyle <pgn> <player> [positions <n>] [depth <n>]` | Spielstil eines Spielers und die ähnlichsten Profile, siehe [Stil eines Spielers](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile#stil-eines-spielers). Exit-Code 0, 1 wenn die Datei oder eine Partie des Spielers fehlt, 2 bei falschen Argumenten. |
| `sice tune` | Gibt die einstellbaren Suchkonstanten im SPSA-Format von OpenBench aus, siehe [Die Suche tunen](https://github.com/silitho/SiCE/wiki/Die-Suche-tunen-SPSA). |
| `sice epd <file> [ms]` | EPD-Testsuite: durchsucht jede Stellung `ms` Millisekunden (Standard 1000), gibt je Stellung eine Zeile und `Solved: <n>/<total> (<p> %)` aus, siehe [EPD-Testsuiten](https://github.com/silitho/SiCE/wiki/EPD-Testsuiten). Exit-Code 1, wenn die Datei nicht lesbar ist oder keine brauchbare Stellung enthält. |

Regeln:

- Die Optionen werden von links nach rechts angewendet; ein späterer Wert überschreibt einen
  früheren. Dann läuft der Befehl und SiCE beendet sich.
- Werte aus `--hash`, `--threads`, `--book`, `--syzygy` und `--option` werden zu den Standardwerten,
  die `uci` meldet. Eine Oberfläche, die ihr eigenes `setoption` schickt, überschreibt sie trotzdem.
- Probleme mit einem Wert (unbekannte Option, Datei nicht gefunden, Wert begrenzt) werden wie bei
  `setoption` gemeldet (`info string …`), und SiCE macht weiter.
- Eine FEN kann als ein Argument in Anführungszeichen oder als mehrere Argumente angegeben werden:
  `sice eval "8/8/8/8/8/8/k7/4K2Q w - - 0 1"`.
- Exit-Codes: 0 Erfolg, 1 Befehl fehlgeschlagen (z. B. `info string error: invalid FEN`), 2 ungültiger
  Aufruf. Ein ungültiger Aufruf (unbekanntes Argument, fehlender Wert, Zahl erwartet, unbekannter
  Befehl) gibt `error: <reason>` und `try 'sice --help'` auf stderr aus und liest keine Eingabe.

Beispiele:

```sh
sice --hash 256 --threads 4 --profile aggressive.txt          # Start für eine Oberfläche mit diesen Einstellungen
sice --book books/performance.bin --syzygy /data/syzygy       # mit Buch und Tablebases
sice --profile aggressive.txt eval "r1bqkbnr/pppp1ppp/2n5/4p3/4P3/5N2/PPPP1PPP/RNBQKB1R w KQkq - 2 3"
sice bench 10
```

Eine FEN, deren Rochadefeld Linienbuchstaben nutzt (Shredder-FEN, z. B. `HFhf`), wird als Chess960 gelesen.

## Startdatei sice.ini

Beim Start liest SiCE die erste Datei, die es findet: `sice.ini` neben dem Programm, dann
`~/.sice.ini` (Windows: `%USERPROFILE%\sice.ini`). Jede Zeile ist `<Name> = <Value>` oder
`setoption name <Name> value <Value>`; leere Zeilen und Zeilen, die mit `;` oder `#` beginnen,
werden ignoriert. Beispiel:

```ini
; meine SiCE-Standardwerte
Hash = 256
Threads = 4
SyzygyPath = /Users/me/syzygy
MainBookFile = books/main.bin
```

`sice.example.ini` im Hauptordner ist eine Vorlage mit allen Optionen, ihren Standardwerten und
Bereichen. Jede Einstellung darin ist auskommentiert, und unter diesem Namen lädt SiCE sie nicht:
Kopiere sie nach `sice.ini` und entferne das `;` vor den Einstellungen, die du ändern willst. Liegt
`sice.ini` neben dem Programm, wird `~/.sice.ini` nicht gelesen, auch wenn jede Zeile in `sice.ini`
auskommentiert ist.

Die Werte werden zu den Standardwerten, die `uci` meldet, wie Parameter der Kommandozeile. Diese
werden danach angewendet und haben Vorrang, und ein `setoption` der Oberfläche hat Vorrang vor
beiden. Unbekannte Optionen und unlesbare Zeilen ergeben `info string warning: <file> line <n>: …`.
`--no-ini` überspringt die Datei (nützlich für Tests und Benchmarks); `--help` und `--version` lesen
sie nie.

`--config <file>` liest stattdessen die angegebene Datei, zum Beispiel um mehrere Einrichtungen
nebeneinander zu halten (`sice --config tal.ini`, `sice --config analysis.ini`). Die automatische
Suche entfällt dann. Ist die Datei nicht lesbar, gibt SiCE `error: cannot read config file <file>`
aus und endet mit Code 2.
