<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Opening-book)

SiCE liest Polyglot-Bücher (`.bin`). Mit `OwnBook` = true fragt es vor jeder Suche zuerst
`GuideBookFile` und dann `MainBookFile` (auch `BookFile`); bei einem Treffer antwortet es sofort mit
`bestmove`, ohne zu suchen. Nicht benutzt bei `go infinite`, `go ponder`, `go mate`,
`go searchmoves` und im Chess960-Modus.

- **Auswahl:** zufällig, nach den Buchgewichten. `BookFilter` verwirft Züge, deren Gewicht unter
  diesem Prozentsatz des Gesamtgewichts liegt; `BookBestMove` = true spielt immer den schwersten Zug.
  Derselbe `RandomSeed` ergibt dieselbe Wahl.
- **Buchtiefe:** Bei begrenzter Stärke (oder einem `NpsLimit` von 1 bis 100000) wird das Buch nur
  bis zur Buchtiefe benutzt, NpsLimit · 256 / 100000 Halbzüge (siehe Eichtabelle oben). `BookDepth`
  (Halbzüge, 0 = keine Grenze) begrenzt sie in jedem Fall; die kleinere Grenze gilt.
- **Buchlernen:** Mit `BookLearning` = true merkt sich SiCE die Buchzüge, die es in einer Partie
  gespielt hat. Der Durchschnitt seiner ersten 6 Suchen nach dem Buch (mindestens 2, falls die
  Partie früher endet) bewertet diese Züge und wird in `BookLearnFile` gespeichert (Standard
  `sice.lrn` im Arbeitsverzeichnis). In späteren Partien wird das Gewicht eines bewerteten Zugs mit
  (100 + Durchschnitt) / 100 multipliziert, zwischen 10 % und 300 %: Eröffnungen, die gut liefen,
  werden öfter gespielt, schlechte seltener. Lösche die Datei, um alles zu vergessen.
- **Rodent-Optionen:** `UseBook` = false schaltet das Buch ebenfalls ab (Profile können es setzen);
  `VerboseBook` = true gibt alle Buchzüge der Stellung mit Gewicht und Anteil aus als
  `info string book main: e2e4 120 (60%) d2d4 80 (40%)`. `UCI_AnalyseMode` schaltet das Buch auch ab.
- **Suchpfad:** der Name wie angegeben (absolut oder relativ zum Arbeitsverzeichnis), dann
  `books/<name>` und `<name>` neben dem SiCE-Programm.
- **Fehlende Datei:** `info string error: book not found: <name>`; SiCE spielt ohne dieses Buch.
  Buchpfade aus Persönlichkeitsprofilen, die es nicht gibt, werden stillschweigend übergangen.
- **Leere oder beschädigte Datei:** `info string error: book is empty: <name>` oder
  `info string error: book is damaged: <name>`; SiCE spielt ohne dieses Buch. Ein Buch gilt als
  beschädigt, wenn seine Größe kein Vielfaches von 16 Byte ist oder die Einträge nicht nach
  Schlüssel sortiert sind, zum Beispiel nach einem abgebrochenen Download oder wenn die Datei kein
  Polyglot-Buch ist.

## Das Buch im Konsolenmodus prüfen

`book` listet die Züge der aktuellen Stellung, zuerst aus `GuideBookFile`, dann aus `MainBookFile`,
die schwersten zuerst. Es funktioniert auch, wenn `OwnBook` aus ist:

```
setoption name MainBookFile value mybook.bin
book
Main book: mybook.bin
  e4      e2e4   weight   120   60%
  d4      d2d4   weight    80   40%
SiCE does not use the book here: OwnBook is off
```

- Die Gewichte sind die der Datei, vor `BookFilter` und `BookLearning`. Ein Zug in der Liste kann
  also einer sein, den SiCE nie spielt, etwa mit einem Anteil unter `BookFilter`.
- SiCE spielt zuerst aus dem Führungsbuch; das Hauptbuch zählt nur, wenn das Führungsbuch keinen
  brauchbaren Zug hat.
- Die letzte Zeile erscheint nur, wenn SiCE das Buch in dieser Stellung nicht fragen würde, und
  nennt den Grund (`OwnBook`, `UseBook`, `UCI_AnalyseMode`, Chess960, `BookDepth` oder die
  begrenzte Stärke).
- `no moves for this position`: Die Stellung steht nicht in diesem Buch. Ganz ohne Buch:
  `No book open. Set one with: …`.

## Ein Buch aus PGN bauen

`makebook <pgn> <bin> [plies <n>] [min <n>] [side white|black|both] [player <name>]` (UCI-Modus,
Konsolenmodus oder `sice makebook …` auf der Kommandozeile) baut aus den Hauptvarianten der Partien
einer PGN-Datei ein Polyglot-Buch, zum Beispiel dein eigenes Persönlichkeitsbuch:

```
sice makebook games.pgn books/mybook.bin plies 24 min 5 side white
```

- `plies` (Standard 30): wie viele Halbzüge jeder Partie ins Buch kommen.
- `min` (Standard 3): So viele Partien braucht ein Zug mindestens, um behalten zu werden.
- `side` (Standard `both`): nur die Züge von Weiß oder nur die von Schwarz, z. B. für ein
  Repertoirebuch.
- `player` (Standard alle Spieler): nur die Züge dieses Spielers, mit dem Namen geschrieben wie
  unter [Stil eines Spielers](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile#stil-eines-spielers) erklärt. Das Buch enthält dann, womit der
  Spieler gepunktet hat, sodass SiCE die Eröffnungen deines nächsten Gegners gegen dich spielen
  kann: `sice makebook games.pgn books/opponent.bin min 1 player Carlsen, Magnus`. Zusammen mit
  `side` erfasst es nur die Partien mit dieser Farbe. Partien ohne den Spieler zählen als
  übersprungen.
- **Gewichte:** Jede Partie gibt dem gespielten Zug 2 Punkte für einen Sieg und 1 für ein Remis der
  Seite, die ihn gespielt hat, nichts für eine Niederlage. Züge, die nie punkteten, fallen weg. Ist
  ein Gewicht größer als 65535, werden alle Gewichte im Verhältnis verkleinert.
- Partien ohne Ergebnis (`*`), Chess960-Partien und Partien mit Chess960-Anfangsstellung werden
  übersprungen. Ein illegaler oder unlesbarer Zug beendet die Partie an dieser Stelle; die Züge davor
  zählen.
- SiCE meldet `info string makebook: games … used … skipped … bad moves … positions …` und
  `info string makebook: wrote <bin> entries … positions … time … ms` oder
  `info string error: makebook: …`. Eine vorhandene Datei wird überschrieben.
