<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Search-output)

Nach jeder abgeschlossenen Iteration gibt SiCE
`info depth … seldepth … multipv … score cp|mate … nodes … nps … hashfull … tbhits … time … pv …`
aus. `score cp` ist in Centipawns aus Sicht der Seite am Zug, `score mate n` zählt Züge (negativ:
SiCE wird mattgesetzt). Bewertungen außerhalb eines Aspirationsfensters tragen `lowerbound` oder
`upperbound`. Mit `MultiPV` über 1 werden diese Zwischenzeilen weggelassen, sodass jede Tiefe genau
eine Zeile je `multipv`-Nummer zeigt.
Ist `UCI_ShowWDL` an, folgt auf die Bewertung `wdl <w> <d> <l>`: die erwarteten Quoten für Sieg,
Remis und Niederlage in Promille aus Sicht der Seite am Zug, geschätzt aus Bewertung und Zugnummer
(eine Mattbewertung gibt `1000 0 0` oder `0 0 1000`). Die Schätzung stammt aus dem eigenen
Gewinnquotenmodell von SiCE, angepasst an etwa 2 600 Selbstspielpartien (Tiefe 9): Früh in der Partie
gewinnt ein Vorsprung von etwa 0,85 Bauern die Hälfte der Partien, in Zug 40 etwa 1,3 Bauern, weil
längere Partien öfter remis enden.
Ist `NormalizeEval` an, wird `score cp` (und die Bewertung in der Denkausgabe von XBoard und Konsole)
durch diesen 50-%-Wert geteilt, sodass +1,00 immer 50 % Gewinnchance heißt, unabhängig von der
Zugnummer, und Bewertungen verschiedener Versionen und Profile vergleichbar werden. Matt- und
Tablebase-Bewertungen bleiben, wie sie sind; `wdl` nutzt weiter die Rohbewertung.
Nach einer Sekunde wird `info currmove … currmovenumber …` gezeigt. Ohne legalen Zug antwortet SiCE
`info depth 0 score mate 0` (Matt) oder `info depth 0 score cp 0` (Patt) und `bestmove 0000`.

**`Detect Fortress`** (Standard false) gibt in der Analyse (`go infinite`, `UCI_AnalyseMode` oder der
Konsolenbefehl `analyze`) einen Hinweis, wenn ein Vorteil von mindestens einem Bauern nicht mehr
wächst:

    info string possible fortress: score almost unchanged from depth 9 to 20, the advantage may not be winnable

In einer gewonnenen Stellung steigt die Bewertung normalerweise mit der Tiefe; in einer Festung steht
sie still. SiCE meldet das ab Tiefe 20, wenn die letzten 12 Tiefen höchstens 10 Centipawns
auseinanderliegen. Es meldet es auch, wenn die letzten 10 Tiefen höchstens 5 % der Bewertung
auseinanderliegen und die stärkere Seite Bauern hat, aber in jeder dieser Hauptvarianten höchstens
einmal schlägt oder einen Bauern zieht. Bewegt sich die Bewertung später um mehr als 20 Centipawns
und mehr als 10 %, nimmt SiCE den Hinweis zurück
(`possible fortress withdrawn: score changed at depth …`). Es ist nur ein Hinweis: Ein Gewinn, der
einen sehr langen Plan braucht, kann wie eine Festung aussehen, und eine Festung mit wandernder
Bewertung wird übersehen. Steht die Stellung schon aus einer früheren Analyse in der Hashtabelle,
zählen nur Tiefen darüber, der Hinweis kommt dann später. Keinen Hinweis gibt es, wenn Tablebases
oder Bitbases das Ergebnis kennen, mit `Use MCTS` oder im XBoard-Modus.

**`Avoid Repetitions`** (Standard false) macht die Varianten in gewonnenen Stellungen leichter lesbar.
Es wirkt nur in der Analyse (`go infinite`, `UCI_AnalyseMode`, der Konsolenbefehl `analyze` und
`analyze` in XBoard). SiCE wertet eine innerhalb einer Variante wiederholte Stellung ohnehin als
Remis, aber die gewinnende Seite kann trotzdem hin und her ziehen, während der Gegner Wartezüge
macht. Mit dieser Option zählt, sobald eine Seite mindestens 1,5 Bauern vorne ist, auch ein Zug als
Remis, der alle Figuren dieser Seite in eine frühere Aufstellung der Variante zurückbringt, sodass
SiCE eine Variante mit Fortschritt sucht. Schlag- und Bauernzüge beginnen die Zählung neu, und Züge
aus dem Schach sind ausgenommen.

Die Einschränkung kann einen Gewinn verdecken, der ein solches Manöver braucht, vor allem die
Triangulation in Bauernendspielen (der König verliert ein Tempo, indem er im Dreieck läuft). Sinkt
der Vorsprung unter 0,75 Bauern, gibt SiCE die Einschränkung für den Rest der Suche auf. Das fängt
nicht jeden Fall: Die Bewertung kann hoch bleiben, während SiCE den besten Zug übersieht, oder ein
langsamerer Gewinn wird gezeigt. Lass die Option in Bauernendspielen aus und prüfe ein
überraschendes Ergebnis ohne sie. Die Bewertungen unterscheiden sich auch etwas, und solange die
Einschränkung aktiv ist, teilt die Analyse keine Hasheinträge mit Suchen ohne die Option. Keine
Wirkung mit `Use MCTS`.

**`Minimal Reporting`** (Standard 0) verringert die Ausgabe für langsame Oberflächen und
Turnierserver: `info`-Zeilen (auch `currmove`) für Tiefen unter dem Wert werden nicht ausgegeben. Vor
`bestmove` gibt SiCE immer mindestens eine Zeile aus, die letzte abgeschlossene, damit die letzte
`pv` mit dem bestmove beginnt. Beispiel: Mit 10 gibt `go depth 12` nur die Tiefen 10 bis 12 aus.
