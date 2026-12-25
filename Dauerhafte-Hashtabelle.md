<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Persistent-hash)

Für lange Analysen und Fernpartien lässt sich die Hashtabelle auf der Platte aufbewahren:
`setoption name Hash File value <file>`, nach der Analyse `setoption name Save Hash to File` und
später `setoption name Load Hash from File`, um dort weiterzumachen. Die Datei ist so groß wie die
Hashtabelle (`Hash` MB); beim Laden wird diese Größe übernommen. SiCE antwortet
`info string hash saved: …` / `info string hash loaded: …` oder mit `info string error: …`.
`Never Clear Hash` behält die Tabelle über `ucinewgame` hinweg. Eine Hashdatei passt nur zu
SiCE-Builds auf Rechnern mit derselben Byte-Reihenfolge; andere Dateien werden abgelehnt.
