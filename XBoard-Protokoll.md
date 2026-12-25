<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/XBoard-protocol)

Für WinBoard, XBoard und andere Oberflächen ohne UCI spricht SiCE das XBoard/CECP-Protokoll
(Version 2). Es startet, wenn die erste Eingabe `xboard` ist. Suche, Optionen und Stärke sind wie im
UCI-Modus.

- `protover 2` wird mit den Fähigkeiten beantwortet (`ping`, `setboard`, `usermove`, `time`, `draw`,
  `analyze`, `memory`, `smp`, `egt="syzygy"`, Varianten `normal` und `fischerandom`) und einer Zeile
  `feature option=…` je UCI-Option, damit die Oberfläche die Engine-Einstellungen zeigen kann. Nicht
  gelistet sind `Hash`, `Threads` und `SyzygyPath` (zu setzen mit `memory`, `cores` und `egtpath`),
  `Ponder`, `UCI_Chess960` und `UCI_EngineAbout`.
- Unterstützte Befehle: `new`, `variant`, `force`, `go`, `playother`, `usermove` (und bloße Züge),
  `?` (jetzt ziehen), `level`, `st`, `sd`, `time`, `otim`, `post`, `nopost`, `setboard`, `undo`,
  `remove`, `analyze`, `exit`, `ping`, `result`, `memory` (setzt `Hash`), `cores` (`Threads`),
  `egtpath syzygy <path>` (`SyzygyPath`), `option <name>=<value>` (Check-Optionen: `1` oder `0`),
  `quit`. `computer`, `name`, `rating`, `random` werden angenommen und ignoriert.
- `hard` schaltet das Pondern ein, `easy` aus. Während der Gegner überlegt, durchsucht SiCE die
  erwartete Antwort; kommt sie, läuft die Suche einfach weiter (Ponderhit), sonst stoppt sie, und
  SiCE durchsucht die neue Stellung.
- `draw` (Remisangebot): SiCE nimmt mit `offer draw` an, wenn seine letzte Bewertung für sich nicht
  besser als ein Remis ist (−`Contempt`). Selbst bietet es Remis (`offer draw`) nach denselben Regeln
  wie im Konsolenmodus an, und mit `Can resign` sendet es in verlorenen Partien `resign`.
- `hint` antwortet `Hint: <move>` (die erwartete Antwort oder ein Buchzug). Gibt es beides nicht, zum
  Beispiel vor der ersten Suche von SiCE und ohne Buch, gibt es nichts aus.
- `bk` listet die Buchzüge der Stellung mit ihrem Anteil in Prozent.
- SiCE antwortet mit seinen Zügen als `move <move>` (Koordinaten; Chess960-Rochade als
  `O-O`/`O-O-O`) und verkündet eine beendete Partie, z. B. `1-0 {White mates}`. Das ist auch seine
  Antwort auf `go` in einer beendeten Partie und auf einen Zug des Gegners, der die Partie beendet
  (nicht im `force`-Modus). Illegale Eingabezüge werden mit `Illegal move: <move>` beantwortet,
  unbekannte Befehle mit `Error (unknown command): <command>`.
- Mit `post` gibt jede Iteration `<depth> <score> <time in centiseconds> <nodes> <pv>` aus, die
  Bewertung in Centipawns, Matts als 100000 + Züge (negativ, wenn SiCE mattgesetzt wird), die
  Variante in SAN.
