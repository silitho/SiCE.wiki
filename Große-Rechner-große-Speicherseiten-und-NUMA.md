<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Large-machines-large-pages-and-NUMA)

- **`Large Pages`** (Standard an): Die Hashtabelle verlangt große Speicherseiten, was
  Adressübersetzung spart und große Tabellen schneller macht (in einem Test unter Linux etwa 15–20 %
  mehr Knoten pro Sekunde mit 1 GB Hash). Linux nutzt Transparent Huge Pages (sofern nicht auf
  `never` gestellt); Windows braucht für den Benutzer das Recht „Sperren von Seiten im Speicher“
  (Lokale Sicherheitsrichtlinie), sonst werden normale Seiten benutzt; macOS nutzt normale Seiten.
  Nach dem Setzen der Option meldet SiCE `info string large pages: on|off`.
- **`NumaPolicy`** (Standard `auto`): Auf Rechnern mit mehreren NUMA-Knoten (Server mit mehreren
  Sockeln, manche großen AMD-Prozessoren) wird jeder Suchthread reihum an einen Knoten gebunden, und
  die Hashtabelle wird von den gebundenen Threads geleert, damit sich ihr Speicher über die Knoten
  verteilt. Bei einem Knoten (normale Desktops, alle Macs) ändert sich nichts. `none` schaltet die
  Bindung ab. SiCE meldet `info string numa: <n> node(s), binding on|off`.
