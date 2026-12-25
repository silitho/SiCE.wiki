<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Benchmark)

`bench [depth]` (UCI-Modus, Konsolenmodus oder `sice bench [depth]` auf der Kommandozeile)
durchsucht 34 feste Stellungen bis zu einer festen Tiefe (Standard 13) mit `Threads` = 1 und
`Hash` = 16 MB, ohne Buch und Tablebases. Transpositionstabelle und History werden vor jeder
Stellung geleert, sodass die Knotenzahl bei jedem Lauf, auf jeder Plattform und in jedem
`SICE_ARCH`-Build gleich ist.
Die Downloads für Linux und Windows enthalten zwei Engines, für Prozessoren mit und ohne AVX2, und
wählen beim Start eine aus. `sice --cpu` zeigt, welche läuft (`x86-64-avx2` oder `generic`). Um ihre
Geschwindigkeit zu vergleichen, setze die Umgebungsvariable `SICE_CPU=generic`, unter Linux zum
Beispiel `SICE_CPU=generic sice bench`. Ein ohne `tools/universal-build.sh` gebautes Programm kennt
`--cpu` nicht.

Der Download für macOS ist ein universelles Programm für Macs mit Apple Silicon und Intel. Der
Download für Linux auf ARM64 (zum Beispiel Raspberry Pi 4 und 5 mit 64-Bit-System) ist statisch
gelinkt. Beide kennen `--cpu` nicht.
Deine Einstellung `Hash` wird danach wiederhergestellt. Die Zahl ist die Tiefe, nicht die Zahl der
Threads: `bench 4` sucht bis Tiefe 4. Um die Geschwindigkeit mit mehreren Threads zu messen, nimm
[`speedtest`](https://github.com/silitho/SiCE/wiki/Geschwindigkeitstest).
Steht `Threads` über 1, gibt `bench` zur Erinnerung vor den Stellungen eine Zeile
`Note: bench always searches with 1 thread …` aus; die Zeilen `Nodes:` und `NPS:` bleiben gleich.

```
Position 1/34: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1  bestmove e2e4
...
Nodes: 4118123
NPS: 1580000
Time: 2606
```

`Nodes` ist ein Fingerabdruck der Suche: Jede Änderung an Suche oder Bewertung ändert ihn.
`bench` ist auch der Trainingslauf für den profilgesteuerten Build (`tools/pgo-build.sh`, siehe
README).
