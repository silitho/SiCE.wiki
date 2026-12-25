<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Tuner)

`tuner` ist ein eigenes Programm (Build-Ziel `tuner`, nicht Teil von `sice`). Es tunt die
Bewertungsparameter mit der Texel-Methode an Stellungen mit bekannten Partieergebnissen und schreibt
das Ergebnis als Persönlichkeitsprofil, das `PersonalityFile` laden kann.

```
tuner --data <file> --out <file> [--method local|adagrad] [--iterations <n>] [--epochs <n>]
      [--rate <x>] [--params <list>] [--threads <n>] [--lambda <x>]
```

| Argument | Wirkung |
| :-- | :-- |
| `--data <file>` | Trainingsdaten, eine Stellung je Zeile: `<FEN> c9 "1-0";`, `"0-1";` oder `"1/2-1/2";`, wahlweise gefolgt von der Suchbewertung `ce <n>;`. Ungültige Zeilen werden gezählt und übersprungen. |
| `--out <file>` | Ergebnisdatei, Zeilen `setoption name <Parameter> value <n>` (Rodent-Namen). |
| `--method <m>` | `local` (Standard): lokale Suche, jeder Parameter ±Schritt. `adagrad`: Gradientenabstieg (siehe unten), bei großen Datenmengen viel schneller. |
| `--iterations <n>` | `local`: Durchgänge über alle Parameter; `adagrad`: Linearisierungen (Standard 10). |
| `--epochs <n>` | Nur `adagrad`: Gradientenschritte je Linearisierung (Standard 200). |
| `--rate <x>` | Nur `adagrad`: Lernrate in Parametereinheiten (Standard 2.0); halbiert, wenn eine Iteration den Fehler nicht senkt. |
| `--params <list>` | Durch Komma getrennte Parameternamen (Profilnamen wie `PawnValueMg` oder interne wie `N_ATT1`). Standard: alle bewerteten Parameter außer den Gewichten. |
| `--threads <n>` | Threads für die Fehlerberechnung (Standard: alle Kerne). |
| `--lambda <x>` | Anteil des Partieergebnisses am Ziel, 0 bis 1 (Standard 1: nur Partieergebnis), siehe unten. |
| `--help` | Aufrufhilfe. |

Ohne `--data` oder `--out` gibt der Tuner einen Fehler und die Aufrufhilfe aus und endet mit Code 2.
Er passt zuerst die Skalierungskonstante K an und gibt dann `Error before`, je Iteration eine Zeile
und `Error after` aus.

**Adagrad:** Jede Iteration nimmt die ruhigen Endstellungen der Ruhesuche aller Trainingsstellungen,
misst, wie stark jeder Parameter ihre Bewertung ändert, macht `--epochs` Adagrad-Schritte auf diesem
linearen Modell und prüft dann die gerundeten Parameter am echten Fehler. Eine Änderung bleibt nur,
wenn der echte Fehler sinkt. Beispiel an 20 000 Stellungen mit einem Thread: Ein `local`-Durchgang
dauerte 10 s und senkte den Fehler von 0,0912 auf 0,0900, eine `adagrad`-Iteration dauerte 3 s und
erreichte 0,0858.

**Gemischtes Ziel:** Ein einzelnes Partieergebnis sagt wenig über eine Stellung der Partie. Mit
`--lambda <x>` lernt der Tuner aus x · Partieergebnis + (1 − x) · Gewinnquote der Suchbewertung. Die
Suchbewertung ist die Operation `ce <n>;`, die `datagen` schreibt (Centipawns, Seite am Zug). Ihre
Gewinnquote stammt aus derselben Kurve und Konstante K, die der Tuner für die Bewertung nutzt; K
selbst wird immer an die Partieergebnisse angepasst. Stellungen ohne `ce` behalten das Partieergebnis
als Ziel; hat keine Stellung eines, bricht der Tuner mit Exit-Code 1 ab. `Error before` und
`Error after` beziehen sich auf das gemischte Ziel, vergleiche sie also nur zwischen Läufen mit
demselben `--lambda`.

**Speicher:** Der Tuner hält jede Trainingsstellung als FEN-Zeile und stellt das Brett nur auf,
während er sie bewertet, Block für Block. 3,35 Millionen Stellungen brauchen mit `--method adagrad`
etwa 0,7 GB, mehrere Millionen passen also auf einen gewöhnlichen Rechner.

## Trainingsdaten aus Selbstspiel

`datagen <out> <games> [depth <n>] [random <plies>] [seed <n>] [threads <n>]` (UCI-Modus,
Konsolenmodus oder `sice datagen …`) spielt Partien gegen sich selbst und schreibt Trainingsdaten für
den Tuner:

- Jede Partie beginnt mit `random` (Standard 8) zufälligen legalen Zügen, dann suchen beide Seiten
  bis `depth` (Standard 6). `seed` (Standard 1) macht die Eröffnungen wiederholbar.
- Ab Halbzug 16 wird jede ruhige Stellung (nicht im Schach, bester Zug weder Schlag noch Umwandlung,
  Bewertung unter 20 Bauern) als `<FEN> c9 "<result>"; ce <score>;` mit dem Partieergebnis und der
  Suchbewertung in Centipawns aus Sicht der Seite am Zug geschrieben.
- Eine Partie endet nach den Regeln (Matt, Patt, 50 Züge, Wiederholung, zu wenig Material), nach 400
  Halbzügen (Remis) oder durch Abschätzung: 4 Halbzüge mit mindestens 15 Bauern für eine Seite
  (Sieg) oder ab Halbzug 80 12 Halbzüge innerhalb von ±0,10 (Remis).
- Eine Partie endet auch, sobald die Tabellen das Ergebnis kennen: mit `SyzygyPath` ab der Größe der
  größten Tabelle (höchstens `SyzygyProbeLimit` Steine), sonst durch die eingebauten Bitbases bei
  3 Steinen oder bei 4 Steinen ohne Bauern. Gewinne, die die 50-Züge-Regel verhindert, zählen mit
  Syzygy als Remis (außer `Syzygy50MoveRule` ist aus); die Bitbases kennen diese Regel nicht.
  `SyzygyProbeLimit` 0 und `Bitbases` aus schalten das ab.
- Ohne Syzygy berechnet SiCE jede Bitbase, wenn eine Partie sie zum ersten Mal braucht. Das dauert je
  Material bis zu etwa 10 Sekunden und kann kurze Läufe beherrschen; nimm dort Syzygy oder schalte
  `Bitbases` aus. Tabellen mit 4 Steinen und Bauern bräuchten bis zu 90 Sekunden je Stück, daher
  nutzt `datagen` sie nicht.
- `threads <n>` (Standard 1, bis 256) spielt n Partien gleichzeitig. Die Datei ist für jedes n
  gleich. Jede dieser Partien hat eine Hashtabelle mit `Hash` MB, also werden n × `Hash` MB
  gebraucht.
- Es gelten die aktuellen Optionen (`Hash`, `Threads`, Bewertungsparameter, Profil). `Threads` ist
  die Zahl der Suchthreads je Partie; lass sie auf 1, denn nur dann sind die Daten wiederholbar. Die
  Suche selbst nutzt die eingebauten Bitbases nicht.
- Fortschritt alle 10 Partien: `info string datagen: games <n> positions <n> (+w =d -l)`, am Ende
  `info string datagen: tablebase results <n> (syzygy <n>, bitbases <n>)` (von den Tabellen
  entschiedene Partien) und `info string datagen: wrote <out> games <n> positions <n> time <ms> ms`.
  Exit-Code 1, wenn die Datei nicht geschrieben werden kann, 2 bei ungültigen Argumenten.

```
sice datagen data.epd 2000 depth 8 threads 8 --syzygy /path/to/syzygy
tuner --data data.epd --out tuned.txt --method adagrad --lambda 0.7
```
