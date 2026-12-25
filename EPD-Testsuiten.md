<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/EPD-test-suites)

`epd <file> [ms]` (UCI-Modus, Konsolenmodus oder `sice epd <file> [ms]` auf der Kommandozeile) liest
EPD-Stellungen mit den Operationen `bm` (bester Zug) und/oder `am` (zu vermeidender Zug), durchsucht
jede `ms` Millisekunden (Standard 1000) und zählt eine Stellung als gelöst, wenn der bestmove einer
der `bm`-Züge und keiner der `am`-Züge ist. Züge stehen in SAN (`Qg6`, `Rxb2`, `O-O`; `+`, `#`, `!`,
`?` werden ignoriert) oder UCI-Schreibweise; `id "…"` benennt die Stellung. Zeilen, die mit `#`
beginnen, werden übersprungen; Zeilen mit ungültiger Stellung, illegalem Zug oder ohne `bm` und `am`
werden als `info string error: epd line <n>: …` gemeldet und übersprungen.

Die Suche nutzt die aktuellen Einstellungen (`Threads`, `Hash`, Profil, Stärkeoptionen) mit
`MultiPV` 1 und leert Hashtabelle und History vor jeder Stellung. Es wird kein Buch benutzt.

```
sice epd tests/data/wac.epd 100
1/300 WAC.001: bm Qg6  played Qg6  ok
...
300/300 WAC.300: bm g6  played g6  ok
Solved: 266/300 (88.7 %)
Nodes: 57621444
Time: 27883
```

`epd` zeigt auch, ob `Tactical Mode` oder `Tactical Threads` bei deinen Stellungen helfen, zum
Beispiel `sice --threads 4 --option "Tactical Threads=1" epd <file> 1000`. In unserem Test taten sie
es nicht: Mit 4 Threads und 0,25 Sekunden je Stellung löste an 605 schweren Lichess-Aufgaben die
normale Suche 76 %, ein taktischer Thread 73 %, drei 69 % und der `Tactical Mode` 68 %; mit 1 Sekunde
auf einem Apple M4 94, 94, 92 und 90 %. Manche Aufgaben wurden nur mit weniger Beschneidung gelöst,
ein Versuch kann sich also lohnen, wenn eine Analyse etwas zu übersehen scheint.
