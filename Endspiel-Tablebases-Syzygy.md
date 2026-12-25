<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Endgame-tablebases-Syzygy)

`setoption name SyzygyPath value <folders>` lädt Syzygy-Tabellen (`.rtbw` WDL und `.rtbz` DTZ, bis
zu 7 Steine) über Fathom. Mehrere Ordner werden durch `:` (macOS, Linux) oder `;` (Windows)
getrennt. SiCE antwortet `info string syzygy: <n> tables, max <k> pieces` oder
`info string error: no Syzygy tables found in <folders>` (Tablebases aus).
`<empty>` schaltet die Tablebases ab.

- **In der Suche** ersetzen die WDL-Tabellen die Bewertung von Stellungen mit höchstens k Steinen,
  direkt nach einem Schlag- oder Bauernzug und ohne Rochaderechte.
- **An der Wurzel** behalten die DTZ-Tabellen nur die Züge, die unter der 50-Züge-Regel das beste
  Ergebnis wahren; die Suche wählt dann unter ihnen. Eine gewonnene Wurzelstellung wird als
  `score cp 19999` gezeigt (verloren: `-19999`), sofern die Suche kein Matt findet.
- `tbhits` zählt die Tablebase-Abfragen, auch die der eingebauten Bitbases.
- **Die Abfragen steuern** (nützlich bei langsamen Laufwerken): `SyzygyProbeLimit` begrenzt die
  Steinzahl (z. B. 5, um von einem 6-Steine-Satz nur die 5-Steine-Tabellen zu nutzen).
  `SyzygyProbeDepth` lässt die Suche Stellungen mit so vielen Steinen wie die größte nutzbare
  Tabelle erst ab dieser Resttiefe abfragen; kleinere Endspiele werden immer abgefragt. Für Tabellen
  auf einer Festplatte setze `SyzygyProbeDepth` auf 8: Komodo nennt das „Smart Syzygy“. Die vielen
  Abfragen in geringer Tiefe gehen dann nur an die kleineren Tabellen, die klein genug sind, um im
  Speicher zu bleiben, und die großen werden viel seltener gelesen. 100 hält sie fast ganz aus der
  Suche heraus. Auf einer SSD behalte den Standard 1. Die Wurzel wird immer abgefragt.
  `Syzygy50MoveRule` aus behandelt Gewinne, die mehr als 50 Züge brauchen (cursed wins), als Gewinne,
  für Partien ohne 50-Züge-Regel.
- **Schwindelmodus** (`Swindle` = true): Ist die Wurzelstellung ein Tablebase-Remis, spielt SiCE
  weiter nur Züge, die das Remis halten, wählt unter ihnen aber durch eine normale Suche ohne
  Tablebases und Bitbases unterhalb der Wurzel und behält so die Stellung, die für den Gegner am
  schwersten ist, statt des ersten Remiszugs. In verlorener Stellung spielt es nur die Züge mit dem
  längsten Weg zur Niederlage (größtes DTZ) und wählt unter ihnen ebenso. Die gemeldete Bewertung
  bleibt das Tablebase-Ergebnis. Nicht aktiv bei `go infinite` oder `UCI_AnalyseMode`.

## Eingebaute Bitbases

Auch ohne Syzygy-Dateien kennt SiCE das Ergebnis jeder Stellung mit bis zu 4 Steinen (Könige
mitgezählt), zum Beispiel KPK, KRKP, KQKR oder KPKP. Option `Bitbases` (Standard an):

- Die Tabellen werden nicht als Dateien mitgeliefert. Sobald eine Partie höchstens 6 Steine
  erreicht, berechnet SiCE in einem Hintergrundthread die Tabellen, die durch Schlagen und Umwandeln
  erreichbar sind (etwa 0,1 s für 3 Steine, einige Sekunden bis etwa eine Minute für 4 Steine mit
  Bauern, je 2 bis 4 MB). Die Suche nutzt jede Tabelle, sobald sie fertig ist; die ersten Züge eines
  solchen Endspiels können sich daher zwischen Läufen unterscheiden. `Bitbases` aus macht die Suche
  vollständig wiederholbar.
- **In der Suche** beendet ein bekanntes Remis die Variante mit der Remisbewertung. Ein bekannter
  Gewinn oder Verlust addiert ±1000 cp zur Bewertung, sodass die Bewertung weiter zum Matt oder zur
  Verwertung führt.
- Syzygy-Tabellen haben Vorrang, wo sie antworten. Die Bitbases ignorieren die 50-Züge-Regel (kein
  4-Steine-Gewinn braucht mehr als 50 Züge) sowie Stellungen mit Rochaderechten oder
  En-passant-Feld. `bench` benutzt sie nicht.
