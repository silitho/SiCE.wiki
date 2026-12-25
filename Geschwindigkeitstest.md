<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Speed-test)

`speedtest [seconds]` (UCI-Modus, Konsolenmodus oder `sice --threads 4 speedtest` auf der
Kommandozeile) misst, wie schnell SiCE mit mehreren Threads sucht. Es durchsucht die 34 Stellungen
von `bench` zweimal: erst mit 1 Thread, dann mit der in `Threads` gesetzten Zahl. Jeder Lauf dauert
`seconds` Sekunden (1 bis 3600, Standard 10), gleich auf die Stellungen verteilt.

```
Speedtest: 34 positions, 10 s per run, Hash 256 MB
Threads 1: Nodes 11170847  Time 9525  NPS 1172792
Threads 4: Nodes 45143406  Time 9532  NPS 4735984
Speedup: 4.04
NPS: 4735984
```

`Speedup` ist die `NPS` des zweiten Laufs geteilt durch die des ersten. Die letzte Zeile ist die
`NPS` mit allen Threads.

- Mit `Threads` = 1 gibt es nur einen Lauf und statt `Speedup` einen Hinweis.
- Die Hashtabelle hat 256 MB oder deine Einstellung `Hash`, falls die größer ist. Beide Läufe
  beginnen mit leerer Tabelle. Deine Einstellung wird danach wiederhergestellt; der Inhalt der
  Tabelle geht verloren.
- SiCE sucht immer mit voller Stärke, ohne Buch, Tablebases und Bitbases.
- Lass den Test auf einem sonst unbeschäftigten Rechner laufen. Die Zahlen schwanken von Lauf zu Lauf
  um einige Prozent, sodass `Speedup` leicht über der Zahl der Threads liegen kann. Anders als bei
  `bench` sind die Knotenzahlen nicht wiederholbar.
