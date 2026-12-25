<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Mate-solver)

`go mate <n>` fragt: Kann die Seite am Zug in höchstens n Zügen Matt erzwingen? Eine
Beweiszahlensuche beantwortet das. Sie ist für Schachprobleme gemacht und beweist ihre Antwort gegen
jede Verteidigung:

```
position fen kbK5/pp6/1P6/8/8/8/8/R7 w - - 0 1
go mate 2
info depth 3 seldepth 3 multipv 1 score mate 2 nodes 128 … pv a1a6 b7a6 b6b7
bestmove a1a6 ponder b7a6
```

- Die Grenze wächst Zug um Zug, sodass SiCE normalerweise das kürzeste Matt findet. Dauert das
  lange, versucht es auch gleich das volle n; ein so gefundenes Matt ist vielleicht nicht das
  kürzeste, und SiCE sagt es: `info string a shorter mate is not excluded, no mate in 3`.
- `info string no mate in <n>` heißt, es ist bewiesen, dass es kein Matt in n oder weniger Zügen
  gibt. SiCE beendet die Suche dann mit dem Zug einer normalen Suche bis Tiefe 8, die zuerst läuft.
- Ruhige Stellungen mit vielen Figuren dauern ab etwa n = 5 lange. `movetime`, `nodes`, die Uhr oder
  `stop` beenden die Suche; dann sagt `info string mate search stopped, no mate in <k>`, wie weit der
  Beweis kam. `depth <d>` begrenzt das Matt auf d Halbzüge.
- Mit `MultiPV` über 1 sucht SiCE nach weiteren ersten Zügen, die ebenfalls in höchstens n
  mattsetzen (Nebenlösungen). Um nur bestimmte erste Züge zu prüfen, ergänze `searchmoves`.
- Die Suche läuft in einem Thread (`Threads` hat keine Wirkung) und ignoriert das Eröffnungsbuch,
  Syzygy an der Wurzel, `Use MCTS` und alle Stärkebegrenzungen. Die 50-Züge-Regel und Stellungen,
  die schon zweimal in der Partie vorkamen, zählen als Remis.
- Ihre Tabelle belegt zusätzlich bis zur Größe von `Hash`, mindestens 64 MB, nur während sie läuft.
