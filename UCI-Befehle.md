<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/UCI-commands)

SiCE setzt das UCI-Protokoll um (April 2006): `uci`, `isready`, `ucinewgame`,
`position startpos|fen <FEN> [moves …]`, `go`, `stop`, `ponderhit`, `setoption`, `quit`.

`go` versteht `wtime`, `btime`, `winc`, `binc`, `movestogo`, `movetime`, `depth`, `nodes`, `mate`,
`infinite`, `ponder` und `searchmoves`. `go mate <n>` startet den [Mattlöser](https://github.com/silitho/SiCE/wiki/Mattlöser).

Endet die Eingabe (Dateiende auf stdin, z. B. `printf "uci\nposition startpos\ngo depth 5\n" | sice`),
wird eine laufende Suche mit natürlichem Ende (`depth`, `nodes`, `mate`, `movetime`, Uhr) zu Ende
geführt und ihr `bestmove` ausgegeben, bevor SiCE sich beendet; ein abschließendes `quit` ist nicht
nötig. `go infinite` und `go ponder` werden am Eingabeende gestoppt.

Zusätzliche Befehle, auch im UCI-Modus:

| Befehl | Wirkung |
| :-- | :-- |
| `d` / `print` | Brett, `Fen: …`, `Key: …` (Polyglot-Schlüssel, 16 Hex-Ziffern), Seite am Zug. |
| `eval` | Statische Bewertung der aktuellen Stellung, nach Termen aufgeschlüsselt (siehe unten). |
| `explain` | Die aktuelle Stellung in Worten, siehe [Der Befehl `explain`](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV#der-befehl-explain). |
| `perft <depth> [FEN]`, `divide <depth> [FEN]` | Prüfung des Zuggenerators an der aktuellen (oder angegebenen) Stellung. |
| `bench [depth]` | Benchmark, siehe [Benchmark](https://github.com/silitho/SiCE/wiki/Benchmark-DE). |
| `speedtest [seconds]` | Knoten pro Sekunde mit 1 Thread und mit allen Threads, siehe [Geschwindigkeitstest](https://github.com/silitho/SiCE/wiki/Geschwindigkeitstest). |
| `epd <file> [ms]` | EPD-Testsuite, siehe [EPD-Testsuiten](https://github.com/silitho/SiCE/wiki/EPD-Testsuiten). |
| `makebook <pgn> <bin> […]` | Baut ein Polyglot-Buch aus PGN-Partien, siehe [Ein Buch aus PGN bauen](https://github.com/silitho/SiCE/wiki/Eröffnungsbuch#ein-buch-aus-pgn-bauen). |
| `annotate <pgn> <out> […]` | Kommentiert die Partien einer PGN-Datei, siehe [Analyse und Kommentierung](https://github.com/silitho/SiCE/wiki/Konsolenmodus#analyse-und-kommentierung). |
| `puzzles <pgn> <out> […]` | Übungsstellungen aus den Partien einer PGN-Datei als EPD, siehe [Aufgaben aus deinen Partien](https://github.com/silitho/SiCE/wiki/Konsolenmodus#aufgaben-aus-deinen-partien). |
| `datagen <out> <games> […]` | Trainingsdaten aus Selbstspiel für den Tuner, siehe [Trainingsdaten aus Selbstspiel](https://github.com/silitho/SiCE/wiki/Tuner-DE#trainingsdaten-aus-selbstspiel). |
| `checkprofile <file>` | Prüft ein Persönlichkeitsprofil, ohne es zu laden, siehe [Persönlichkeitsprofile](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile). |
| `fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` | Stil-Fingerabdruck eines Profils aus Selbstspiel, siehe [Persönlichkeitsprofile](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile). |
| `playerstyle <pgn> <player> […]` | Spielstil eines Spielers und die ähnlichsten Profile, siehe [Stil eines Spielers](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile#stil-eines-spielers). |
| `montecarlo [games <n>] [depth <n>] [seed <n>]` | Monte-Carlo-Analyse der aktuellen Stellung: SiCE spielt von ihr aus `games` schnelle Partien gegen sich selbst (Standard 100) mit fester `depth` (Standard 6), wählt in den ersten 16 Halbzügen zufällig unter den Zügen, die höchstens 0,25 Bauern hinter dem besten liegen, und meldet Sieg-, Remis- und Verlustquote für die Seite am Zug sowie die acht häufigsten Fortsetzungen (drei Halbzüge) mit ihren Ergebnissen, z. B. `3...Nf6 4.Nc3 Bc5  5 games  +1 =3 -1  score 50.0 %`. Volle Stärke, kein Buch; `seed` (Standard 1) macht Läufe wiederholbar. Eine zweite Meinung für unklare Stellungen und Eröffnungsvarianten, kein Suchmodus (vergleiche die Option `Use MCTS`). |

Fehler werden als `info string …` gemeldet und stoppen die Engine nie: unbekannte Befehle
(`info string unknown command: …`), unbekannte Optionen (`info string unknown option: …`), ungültige
Werte (`info string error: invalid value for …`), ungültige FEN (`info string error: invalid FEN`,
die vorige Stellung bleibt; dazu zählen FENs mit mehr als 128 Zeichen, ein Halbzugzähler über 150,
Rochaderechte, die nicht zur Stellung passen, und ein En-passant-Feld auf der falschen Reihe) und
illegale Züge in `position … moves` (`info string error: illegal move …`, die Züge davor werden
ausgeführt).
