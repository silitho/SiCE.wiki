<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Monte-Carlo-tree-search)

`setoption name Use MCTS value true` ersetzt die Alpha-Beta-Suche durch eine Monte-Carlo-Baumsuche
(UCT). Sie spielt anders und liefert mit `MultiPV` günstig zusätzliche Varianten, ist aber deutlich
schwächer als die normale Suche; nutze sie zur Analyse oder zur Abwechslung, nicht für höchste
Stärke.

- Nur der Hauptthread sucht; `Threads` hat in diesem Modus keine Wirkung.
- Jede neue Stellung im Baum wird durch eine Ruhesuche bewertet. Im Baum gefundene Matts sind
  bewiesen und werden als `score mate` gezeigt. Gespielt wird der am häufigsten besuchte Zug.
- `MCTS Explore` stellt ein, wie breit der Baum wächst (Standard 4 = 0,04, am besten in Partien).
  Niedrige Werte können Opfer übersehen; für taktische Analyse probiere 25 bis 50. `MCTS Hash` ist
  der Speicher für den Baum; ist er voll, läuft die Suche weiter, ohne den Baum zu vergrößern.
- `go depth N` endet, wenn die Hauptvariante N Halbzüge lang ist. `info depth` ist die Länge der
  Hauptvariante, `seldepth` der tiefste Punkt des Baums. Ausgaben kommen etwa einmal pro Sekunde.
