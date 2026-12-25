<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Console-mode)

Ist die erste Eingabezeile nicht `uci`, startet SiCE im Konsolenmodus, in dem du ohne Oberfläche
spielst. Nach jedem Zug wird das Brett gezeigt; SiCE antwortet von selbst (nach `new` spielt es
Schwarz).

| Befehl | Wirkung |
| :-- | :-- |
| `new` | Neue Partie ab der Grundstellung, SiCE spielt Schwarz. |
| `new odds queen\|rook\|knight\|pawn` | Vorgabepartie: SiCE spielt Schwarz ohne Dame, ohne den Turm auf a8, den Springer auf b8 oder den Bauern auf f7 (Kurzformen `q`, `r`, `n`, `p`). In dieser Partie spielt es mit zusätzlichem Contempt (+150, +100, +60, +20 cp) auf Sieg; ein einfaches `new` beendet das. |
| `new endgame <pieces>` | Endspieltraining aus einer zufälligen Stellung, z. B. `new endgame KRK`. Du spielst Weiß, SiCE verteidigt; siehe [Endspieltraining](https://github.com/silitho/SiCE/wiki/Konsolenmodus#endspieltraining). |
| `train on\|off [ms <n>] [margin <cp>]` | Trainingsmodus: Nach jedem deiner Züge prüft SiCE ihn mit voller Stärke (`ms` Suchzeit, Standard 1000) und meldet, falls er mindestens `margin` cp (Standard 100) schlechter ist als der beste Zug, `Training: this move loses about 1.25 pawns …`, ohne den besseren Zug zu verraten. Dann nimmt `undo` den Zug zurück, und `continue` lässt SiCE antworten. `train` allein zeigt die Einstellungen. |
| `why [<move>]` | Erklärt einen Zug: SiCE durchsucht die Stellung vor dem Zug (ohne Angabe den zuletzt gespielten, sonst `<move>` in der aktuellen Stellung), vergleicht ihn mit seinem besten Zug und nennt die Bewertungsterme, die sich am Ende beider Varianten am stärksten unterscheiden, z. B. `Best: Nc6 +0.71, Nf6: +0.10 (side to move's view)` und `Difference at the end of both lines: Material +1.02, Piece-square tables -0.64, …` (positive Werte sprechen für den besten Zug). Suchtiefe oder Zeit wie mit `level` eingestellt (die halbe Zeit). Unterscheidet sich kein Term um 0,05 oder mehr, liegt der Unterschied in der Taktik. Führt einer der Züge zum Matt, zeigt SiCE stattdessen diese Variante, z. B. `After Ke8 comes mate in 2: Qg8+ Rf8 Bg6#`. Bewertet SiCE deinen Zug mindestens so hoch wie seine eigene Wahl, sagt es `SiCE finds nothing better than <move>.` |
| `<move>` | Dein Zug in SAN (`Nf3`, `exd5`, `O-O`, `e8=Q`) oder UCI (`g1f3`). Ein illegaler Zug wird mit `Illegal move: <input>` abgelehnt. |
| `undo` | Nimmt den letzten Halbzug zurück (zweimal, um deinen Zug und die Antwort von SiCE zurückzunehmen). |
| `fen [<FEN>]` | Zeigt die aktuelle FEN oder setzt eine neue Stellung. |
| `go` | SiCE spielt die Seite am Zug und behält diese Seite. |
| `level <seconds>` / `level depth <n>` | Bedenkzeit je Zug (Standard 3 s) oder feste Tiefe. |
| `d` / `print` | Brett, `Fen: …`, `Key: …` (Polyglot-Schlüssel) und Seite am Zug. |
| `flip` | Zeigt das Brett von der anderen Seite (Reihe 1 oben). |
| `unicode on` / `unicode off` | Unicode-Schachsymbole statt Buchstaben. |
| `profile <file>` | Lädt ein Rodent-Persönlichkeitsprofil (wie `PersonalityFile`). |
| `force` | SiCE zieht nicht mehr von selbst; du gibst die Züge beider Seiten ein. `go` beendet das. |
| `hint` | Zugvorschlag für die Seite am Zug, z. B. `Hint: Nf3 (g1f3), score +0.35, depth 15` (aus dem Buch: `Hint: e4 (e2e4, book)`). Nutzt das aktuelle `level`; der Zug wird nicht ausgeführt. |
| `hint 1`, `hint 2`, `hint 3` | Derselbe Tipp in Stufen: das Thema, die Figur, der Zug, siehe [Tipps in Stufen](https://github.com/silitho/SiCE/wiki/Konsolenmodus#tipps-in-stufen). |
| `book` | Buchzüge der aktuellen Stellung aus beiden Büchern mit Gewicht und Anteil, siehe [Eröffnungsbuch](https://github.com/silitho/SiCE/wiki/Eröffnungsbuch). Keine Suche, kein Zug. |
| `opening` | ECO-Code und Name der Eröffnung dieser Partie, z. B. `Opening: C65 Ruy Lopez: Berlin Defense`. SiCE zeigt diese Zeile auch unter dem Brett, sobald sich die Eröffnung ändert. Es zählt die Stellung, daher werden Zugumstellungen erkannt. In Chess960 gibt es keine Namen. |
| `explain` | Beschreibt die aktuelle Stellung in kurzen Sätzen: wer besser steht und warum, siehe [Der Befehl `explain`](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV#der-befehl-explain). |
| `threat` | Was der Gegner spielen würde, wenn er am Zug wäre, z. B. `Threat: Qxf7# (h5f7), score #1, line Qxf7#`. Die Bewertung ist aus Sicht des Gegners (`+` ist gut für ihn), die Variante hat bis zu 8 Halbzüge. Nutzt das aktuelle `level` und volle Stärke, auch mit `UCI_LimitStrength`; die Partie ändert sich nicht. Stehst du im Schach, wird nicht gesucht, weil du zuerst das Schach beantworten musst. |
| `savegame <file>` | Hängt die Partie an eine PGN-Datei an, mit den Tags `Event`, `Site`, `Date`, `Round`, `White`, `Black`, `Result`, bei geladenem Profil `SiCEProfile` (Dateiname), mit `UCI_LimitStrength` `SiCEElo`, bei Vorgabepartien oder Partien ab einer FEN `SetUp` und `FEN`, dazu `ECO` und `Opening`, wenn die Eröffnung einen Namen hat. Nach Aufgabe oder vereinbartem Remis hat die PGN dieses Ergebnis; eine laufende Partie wird mit Ergebnis `*` gespeichert. |
| `loadgame <file> [n]` | Stellt Partie `n` (Standard 1) einer PGN-Datei mit allen Zügen auf, zum Weiterspielen oder zum Zurückgehen mit `undo`. SiCE ist danach im `force`-Modus; mit `go` spielt es die Seite am Zug. |
| `autosave <file>` / `autosave off` | Hängt jede beendete Partie an die PGN-Datei an, auch nach Aufgabe oder vereinbartem Remis. `autosave` allein zeigt die Einstellung. |
| `draw` | Bietet Remis an. SiCE nimmt an, wenn seine letzte Bewertung für sich nicht besser als ein Remis ist (−`Contempt`) oder wenn es selbst gerade eines angeboten hat. |
| `analyze` | Endlose Suche mit einer Zeile je Iteration, siehe [Analyse und Kommentierung](https://github.com/silitho/SiCE/wiki/Konsolenmodus#analyse-und-kommentierung). |
| `annotate <pgn> <out> [time <ms>] [margin <cp>]` | Kommentiert die Partien einer PGN-Datei, siehe [Analyse und Kommentierung](https://github.com/silitho/SiCE/wiki/Konsolenmodus#analyse-und-kommentierung). |
| `puzzles <pgn> <out> [time <ms>] [margin <cp>]` | Übungsstellungen aus den Partien einer PGN-Datei als EPD, siehe [Aufgaben aus deinen Partien](https://github.com/silitho/SiCE/wiki/Konsolenmodus#aufgaben-aus-deinen-partien). |
| `eval`, `perft`, `divide`, `bench`, `speedtest`, `epd`, `makebook`, `annotate`, `puzzles`, `datagen`, `checkprofile`, `fingerprint`, `playerstyle`, `montecarlo` | Werkzeuge wie im UCI-Modus. |
| `uci` | Wechselt ins UCI-Protokoll. |
| `help` | Listet alle Befehle auf. |
| `quit` | Beendet das Programm. |

Das Brett nutzt `KQRBNP` für Weiß, `kqrbnp` für Schwarz und `.` für leere Felder, die Reihen 8 bis 1
von oben nach unten. Das Partieende wird als `Result: 1-0`, `0-1` oder `1/2-1/2` mit dem Grund
gemeldet (Matt, Patt, 50-Züge-Regel, zu wenig Material, dreifache Stellungswiederholung).
Mit `Can resign` gibt SiCE verlorene Partien auf (`SiCE resigns. Result: 0-1`). Es bietet Remis an
(`SiCE offers a draw (type draw to accept)`), wenn die Tablebases Remis zeigen oder wenn ab Zug 40
seine letzten fünf Bewertungen alle innerhalb von ±0,10 lagen; höchstens einmal in 20 Halbzügen.

## Endspieltraining

**`new endgame <pieces>`** startet eine neue Partie aus einer zufälligen legalen Stellung. Nenne
zuerst die Figuren von Weiß, dann die von Schwarz, beide mit König: `KQK`, `KRK`, `KBBK`, `KBNK`,
`KPK`, `KQKR`, `KRPKR`, mit insgesamt 3 bis 7 Steinen (Groß- oder Kleinbuchstaben). Du spielst Weiß
und ziehst zuerst, SiCE verteidigt:

```
new endgame KBNK
Endgame KBNK: you play White, SiCE defends. White wins with best play.
```

- Weiß gewinnt in jeder Stellung, die SiCE nachschlagen kann: in den Syzygy-Tabellen (`SyzygyPath`)
  oder sonst in den [eingebauten Bitbases](https://github.com/silitho/SiCE/wiki/Endspiel-Tablebases-Syzygy#eingebaute-bitbases) für bis zu 4 Steine. Die Bitbases
  für 4 Steine ohne Bauern brauchen beim ersten Mal einige Sekunden.
- Sonst sagt SiCE `Result unknown: no table for this material.`, und die Stellung kann remis sein.
  Das gilt für 5 und mehr Steine ohne Syzygy. Bei 4 Steinen mit Bauern (z. B. `KPKP`) werden die
  Bitbases im Hintergrund berechnet, was über eine Minute dauern kann; wiederhole den Befehl später,
  um eine gewonnene Stellung zu bekommen.
- Keine Seite steht im Schach, und Weiß kann mit dem ersten Zug weder schlagen noch umwandeln noch
  mattsetzen.
- Für Material, mit dem Weiß nicht gewinnen kann, etwa `KNNK`, meldet SiCE
  `No position found that White wins with KNNK`, und die laufende Partie geht weiter.
- SiCE spielt bis zum Ende, auch mit `Can resign`. Es nutzt das aktuelle `level` und die aktuelle
  Stärke; für die zäheste Verteidigung lass `UCI_LimitStrength` aus.
- `train on` funktioniert auch hier: SiCE meldet dann einen Zug, der den Gewinn vergibt, und `undo`
  nimmt ihn zurück. `hint` zeigt einen guten Zug, `hint 1` nur sein Thema.
- Mit festem `RandomSeed` ergibt dasselbe Material immer dieselbe Stellung.

## Tipps in Stufen

`hint 1` bis `hint 3` helfen dir, den Zug selbst zu finden. Frage die nächste Stufe nur ab, wenn du
sie brauchst:

```
fen 1rbq1rk1/p1p1bppp/2p2n2/8/Q1BP4/2N5/PP3PPP/R1B2RK1 b - - 0 1
hint 1
Theme: a double attack
hint 2
Piece: rook on b8
hint 3
Hint: Rb4 (b8b4), score +3.66, depth 8
```

- Alle drei Stufen sprechen über denselben Zug. SiCE sucht einmal mit dem aktuellen `level`; die
  nächsten Stufen antworten sofort. Nach einem Zug, einer neuen Stellung oder einem neuen Level
  sucht SiCE neu.
- `hint` ohne Zahl arbeitet wie gewohnt: Es sucht jedes Mal und zeigt den Zug. Danach abgefragte
  Stufen gehören zu diesem Zug.
- Genannt wird nur das erste passende Thema, zum Beispiel `mate in 2`, `win material`,
  `threaten mate`, `a sacrifice`, `a double attack`, `a discovered attack`, `pin a piece`,
  `meet a threat to your material`, `a pawn break` oder `develop a piece`. Steckt nichts Besonderes
  hinter dem Zug, sagt SiCE `improve your position`.
- Das Thema nennt nie ein Feld. Manche Themen verraten die Figur, etwa `advance a passed pawn`.
- Das passt gut zu `train on`: Nach einem gemeldeten Fehler tippe `undo`, dann `hint 1`.

## Analyse und Kommentierung

**`analyze`** durchsucht die aktuelle Stellung ohne Ende und gibt je Iteration eine Zeile aus:
Tiefe, Bewertung, Zeit, Knoten und die beste Variante in SAN, z. B.
`14  +0.34  0.2s  335560  e4 e5 Nf3 Nc6 Bc4`. Die Bewertung ist aus Sicht der Seite am Zug, in
Bauerneinheiten; `#3` heißt Matt in 3, `-#2` wird in 2 mattgesetzt. Während die Analyse läuft,
ändert ein Zug, `undo` oder `new` (ohne Argumente) die Stellung, und die Analyse läuft dort weiter.
`exit` (oder nochmals `analyze`) beendet sie; jeder andere Befehl beendet sie ebenfalls und wird
dann ausgeführt.

**`annotate <pgn> <out> [time <ms>] [margin <cp>]`** (Konsolenmodus, UCI-Modus oder
`sice annotate …` auf der Kommandozeile) durchsucht jeden Zug der Hauptvariante jeder Partie der
PGN-Datei und schreibt die Partien nach `<out>`:

- nach jedem Zug seine Bewertung aus Sicht von Weiß mit der Tiefe, z. B. `{+0.35/14}`
  (Matts ohne Tiefe: `{#3}`);
- war der Zug um mindestens `margin` Centipawns (Standard 50) schlechter als die Wahl von SiCE, das
  Zeichen `$2` (`?`), ab dem Dreifachen `$4` (`??`), und die bessere Variante von SiCE (bis zu 8
  Halbzüge) mit ihrer Bewertung;
- am Ende der Partie eine Zusammenfassung je Seite, z. B.
  `{White: avg loss 17 cp, 7 ?, 5 ?? | Black: avg loss 14 cp, 6 ?, 3 ??}`: der durchschnittliche
  Verlust je Zug gegenüber der Wahl von SiCE in Centipawns und die Zahl der Züge mit `?` und `??`;
- davor dieselben Zahlen je Partiephase, z. B.
  `{Phase middlegame: White: avg loss 31 cp, 5 ?, 3 ?? | Black: avg loss 12 cp, 2 ?, 1 ??}`;
- hat die PGN Uhrzeiten (`%clk`, wie in Partien von Lichess und Chess.com), die Bedenkzeiten:
  `{Time: White: good moves 8.2 s, marked moves 15.3 s, longest 62.0 s (17. Nf3) | Black: …}`
  mit dem Durchschnitt für Züge ohne und mit Zeichen und dem längsten Nachdenken;
- die ursprünglichen Kopfzeilen, dazu `[Annotator "SiCE <version>"]` und, wo sie fehlen, `ECO` und
  `Opening`. Ursprüngliche Kommentare und Varianten werden nicht übernommen.

Das Endspiel beginnt, wenn beide Seiten zusammen höchstens 6 Damen, Türme, Läufer und Springer
haben. Das Mittelspiel beginnt bei 10, oder früher, wenn eine Seite weniger als 4 eigene Figuren auf
ihrer Grundreihe hat. Das Inkrement für die Bedenkzeiten stammt aus dem Tag `TimeControl`; der erste
Zug jeder Seite hat keine Zeit.

`time` ist die Suchzeit je Zug in Millisekunden (Standard 1000). Zahlen außerhalb der erlaubten
Bereiche (`time` 1–3600000, `margin` 1–10000), auch negative, werden auf den nächsten erlaubten Wert
gesetzt. Ein Zug, der nicht der beste ist, wird ein zweites Mal einzeln durchsucht, sodass eine
Partie mit 80 Halbzügen bis zu etwa `2 × 80 × time` dauert. Chess960-Partien (`Variant "Chess960"`)
werden unterstützt; Partien anderer Varianten oder mit ungültiger FEN werden übersprungen. Ein
illegaler Zug beendet die Partie dort mit einem Kommentar. Jede Partie braucht mindestens ein Tag
wie `[Event "?"]`; Partien ohne Tags werden nicht gelesen.
Für den durchschnittlichen Verlust zählen Bewertungen höchstens ±10 Bauern, Matts eingeschlossen,
sodass ein verpasstes Matt nicht die ganze Zahl bestimmt. Die Zahl hängt von `time` ab: Vergleiche
nur Partien, die mit derselben Einstellung kommentiert wurden.

Enthält die Datei mindestens 10 Partien desselben Spielers (gleicher Name in `White` oder `Black`),
schätzt SiCE aus allen zusammen auch die Spielstärke dieses Spielers, z. B.
`info string annotate: player Miller games 12 avg loss 45 cp, performance about 1750 Elo (+-270)`:

- Die Skala ist die der Lichess-Wertungen in Blitz und Schnellschach. Die Schätzung ist an Partien
  von Menschen zwischen 800 und 2400 geeicht; außerhalb davon sagt SiCE `below 800 Elo` oder
  `above 2400 Elo`. Sie ist nicht für Partien von Engines gedacht.
- Sie ist grob: Etwa zwei von drei Spielern liegen im Bereich der Klammer (±270 bei 10 bis 19
  Partien, ±230 ab 20 Partien). `time` spielt ab 50 ms kaum eine Rolle; viel kürzere Zeiten ergeben
  zu niedrige Zahlen. Eine einzelne Partie sagt viel zu wenig, daher gibt es dafür keine Zahl.
- Eine Zeile `info string annotate: phases Miller games 12 opening avg loss 21 cp, middlegame avg loss 58 cp, endgame avg loss 40 cp`
  zeigt, in welcher Phase der Spieler am meisten verliert.
- Partien ab einer aufgestellten Stellung, Chess960-Partien und Partien mit weniger als 20 Halbzügen
  zählen nicht, und bei verringerter Spielstärke von SiCE gibt es keine Schätzung.

SiCE meldet `info string annotate: game <n> plies <n> marked <n>`, die Eröffnung und die
Zusammenfassungen für jede Partie und am Ende
`info string annotate: wrote <out> games <n> marked <n> time <ms> ms`. Eine vorhandene Datei wird
überschrieben.

```
sice annotate mygames.pgn mygames-annotated.pgn time 2000 margin 70
```

## Aufgaben aus deinen Partien

**`puzzles <pgn> <out> [time <ms>] [margin <cp>]`** (Konsolenmodus, UCI-Modus oder `sice puzzles …`
auf der Kommandozeile) sucht Wendepunkte in den Partien einer PGN-Datei und schreibt sie als EPD
nach `<out>`, eine Stellung je Zeile:

```
r1bqkb1r/pppp1ppp/2n2n2/4p2Q/2B1P3/8/PPPP1PPP/RNB1K1NR w KQkq - bm Qxf7#; dm 1; pv Qxf7#; id "Smith - Jones, 2026.12.20, move 4";
```

`bm` ist die Lösung, `pv` die folgende Variante (bis zu 8 Halbzüge), und `id` nennt Partie und Zug.
`ce` ist die Bewertung in Centipawns für die Seite am Zug; bei einem Matt gibt stattdessen `dm` die
Zahl der Züge an. Eine Stellung wird zur Aufgabe, wenn

- der letzte Zug des Gegners mindestens `margin` Centipawns (Standard 200) verlor oder der Spieler
  den besten Zug verpasste; die Stellung nach dem letzten Zug der Partie zählt auch;
- der beste Zug mindestens `margin` besser ist als jeder andere (Bewertungen zählen höchstens
  ±10 Bauern, Matts eingeschlossen);
- der zweitbeste Zug nicht ohnehin gewinnt (unter +3,00) und der beste Zug keine verlorene Stellung
  hinterlässt (mindestens −1,00);
- der Spieler ihn verpasst hat oder er mehr ist als das einfache Zurückschlagen auf dem Feld, auf
  dem der Gegner gerade geschlagen hat.

`time` ist die Zeit je Suche in Millisekunden (Standard 1000). `time` und `margin` haben dieselben
Bereiche wie bei `annotate`, und Zahlen außerhalb werden auf den nächsten erlaubten Wert gesetzt.
Jede Stellung wird einmal durchsucht und die Wendepunkte ein zweites Mal, sodass eine Partie mit 80
Halbzügen etwa das 80- bis 160-Fache von `time` braucht. SiCE sucht immer mit voller Stärke. Dieselbe
Stellung wird nur einmal geschrieben. Chess960-Partien, andere Varianten und Partien ohne Tags
werden wie bei `annotate` behandelt; ein illegaler Zug beendet die Partie, und die Stellung davor
zählt noch. Eine vorhandene Datei wird überschrieben.
SiCE meldet `info string puzzles: game <n> plies <n> found <n>` für jede Partie und am Ende
`info string puzzles: wrote <out> games <n> puzzles <n> time <ms> ms`.

Die Datei funktioniert mit [`epd`](https://github.com/silitho/SiCE/wiki/EPD-Testsuiten), das prüft, wie viele der Aufgaben eine
Engine-Einstellung löst:

```
sice puzzles mygames.pgn puzzles.epd time 2000
sice --option UCI_LimitStrength=true --option UCI_Elo=1500 epd puzzles.epd 1000
```
