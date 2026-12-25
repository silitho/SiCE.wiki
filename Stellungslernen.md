<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Position-learning)

Mit `PositionLearning` = true lernt SiCE über Partien hinweg aus seinen Fehlern, wie das
Stellungslernen von Crafty. Nach jeder eigenen Partiesuche (mit Uhr oder `movetime`, bei voller
Stärke, nicht in der Analyse) vergleicht es die Bewertung mit der seiner vorigen Suche. Fiel sie um
mindestens `PositionLearnMargin` cp (Standard 50), hat die neue Suche ein Problem gefunden, das die
frühere übersah: SiCE speichert die Stellung mit dem Suchergebnis (bester Zug, Bewertung, Tiefe) in
`PositionLearnFile` (Standard `sice-positions.lrn` im Arbeitsverzeichnis) und meldet
`info string position learning: score fell from <a> to <b>, position saved (<n> learned)`.

Vor jeder Suche werden die gelernten Stellungen in die Hashtabelle geladen. Erreicht SiCE später
eine Stellung, von der aus die gelernte erreichbar ist, kennt die Suche schon das tiefere Ergebnis
und läuft nicht wieder in dieselbe Variante, was vor allem gegen Gegner mit festem Repertoire hilft.
Die Datei fasst höchstens 100 000 Stellungen, eine je Zeile (`<key> <move> <score> <depth>`); lösche
sie, um alles zu vergessen. Matt- und Tablebase-Bewertungen werden nicht gelernt.
