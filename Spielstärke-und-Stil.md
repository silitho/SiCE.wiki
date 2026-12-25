<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Playing-strength-and-style)

Ohne Profil und mit `UCI_LimitStrength` = false spielt SiCE mit voller Stärke.

- **`UCI_LimitStrength` + `UCI_Elo`:** Die Elo setzt `NpsLimit`, `EvalBlur` und die Buchtiefe
  gemeinsam. Die Werte stammen aus der Tabelle *Eichung* unten, die an Partien gegen Stockfish mit
  begrenzter Stärke angepasst wurde. Zwischen zwei Zeilen wächst die Geschwindigkeit geometrisch und
  das Rauschen linear. Buchtiefe = NpsLimit · 256 / 100000 Halbzüge (über 100000 nps unbegrenzt).
  Vor der Berechnung der Geschwindigkeit wird die Elo zufällig um bis zu ±25 gestreut (wiederholbar
  mit `RandomSeed`). Solange die Begrenzung an ist, werden die Optionen `NpsLimit` und `EvalBlur`
  nicht benutzt. Das Setzen von `UCI_Elo` oder `UCI_LimitStrength` gibt die wirksamen Werte aus:
  `info string strength: elo <e> nps <n> blur <b> bookdepth <d>` (`elo full` ohne Begrenzung).
- **`SimulateThinkingTime`** (Standard an): Mit `UCI_LimitStrength` und Uhr (`wtime`/`btime`)
  verteilt SiCE seine Zeit wie ein menschlicher Gegner. Erzwungene Züge, Buchzüge und offensichtliche
  Wiederschläge kommen nach 10–30 % der geplanten Zeit (ein Wiederschlag, dessen Suche noch läuft,
  nach bis zu 60 %), andere Züge frühestens nach 50–100 %. Eine schwere Entscheidung, bei der der
  beste Zug ständig wechselt oder mehrere Züge fast gleich gut sind, dauert bis zu 75 % der geplanten
  Zeit länger, aber nie in Zeitnot oder über die harte Grenze hinaus. `stop` beendet das Warten
  sofort. Keine Wirkung bei voller Stärke, `movetime`, `depth`, `nodes` oder `infinite`, auch wenn
  zusätzlich eine Uhr angegeben ist.
- **Menschliche Fehler** (`HumanErrors`, Standard aus; `MoveError`, `BlunderError`,
  `BlunderPercent`): Schwächere Stufen sollen Stellungsideen übersehen und ab und zu einen Bock
  schießen, statt zufällig zu spielen. Mit `UCI_LimitStrength` und `HumanErrors`, unter 2200 Elo
  (b = 2200 − Elo):
  - *Wissensverlust:* Alle Bewertungsterme außer Material und Figuren-Feld-Tabellen werden auf
    100 − b · 60 / 1400 % skaliert (mindestens 40 %, z. B. 58 % bei 1200 Elo).
  - *Fehlerfenster:* `MoveError` = min(b / 14, 100) cp, `BlunderError` = min(b / 3, 450) cp,
    `BlunderPercent` = min(b / 100, 14) %. Für jeden Zug durchsucht SiCE mindestens 4 Varianten;
    jede bekommt einen zufälligen Fehler zwischen 0 und dem Fenster (`BlunderError` mit
    Wahrscheinlichkeit `BlunderPercent`, sonst `MoveError`), und gespielt wird die Variante mit der
    höchsten Summe. Ein schwächerer Zug wird also nur gespielt, wenn er im Fenster liegt; nie, wenn
    ein Matt auf dem Brett ist. Die Wahl ist mit `RandomSeed` wiederholbar.
  - *Zeitnot:* Mit Uhr (`wtime`/`btime`) und `HumanErrors` wachsen die Fehler, wenn die eigene Zeit
    von SiCE knapp wird. Unter einer Reserve von 30 s (Restzeit plus 10 Inkremente) steigt
    `MoveError` linear auf das Doppelte und `BlunderPercent` auf das Dreifache bei 0 s. Bei weniger
    als 30 Zügen bis zur nächsten Zeitkontrolle (`movestogo`) zählt die Restzeit 30 / `movestogo`
    mal. Ab 3 s Inkrement gibt es keine Zeitnot. In Zeitnot meldet SiCE
    `info string time trouble: moveerror <m> blunderpercent <p>`. Gemessen gegen dieselbe Stufe ohne
    diesen Effekt, beide Seiten die ganze Partie in voller Zeitnot (je 300 Partien): etwa −120 Elo
    bei 800, −115 bei 1200, −55 bei 1600 und −30 bei 2000 (jeweils ±35 bis ±40, der Wert bei 2000
    liegt also innerhalb der Fehlergrenze).
  `MoveError`, `BlunderError` und `BlunderPercent` über 0 ersetzen die Werte aus der Elo und wirken
  auch ohne `UCI_LimitStrength` (z. B. in einem Profil); Zeitnot ändert einen so gesetzten
  `MoveError` oder `BlunderPercent` nicht. Die Stärkezeile zeigt dann auch
  `knowledge <k> moveerror <m> blundererror <b> blunderpercent <p>`. `eval`, `bench`, `hint`, `why`,
  `train` und `montecarlo` nutzen immer die volle Bewertung. Die Eichung der Elo-Stufen gilt ohne
  `HumanErrors`; damit spielen die Stufen etwas schwächer.
- **`Adaptive Strength`** (Standard aus): Mit `UCI_LimitStrength` folgt die Stärke der Partie. Nach
  jedem eigenen berechneten Zug mit Uhr oder `movetime` senkt eine Bewertung über +150 cp die Elo um
  50, eine unter −150 cp hebt sie um 50, sonst geht die Elo 25 in Richtung `UCI_Elo` zurück. Die
  Änderung bleibt innerhalb von ±600 Elo (und 800–2800) und wird beim nächsten `go` gemeldet als
  `info string adaptive strength: score <cp> elo <elo> (offset <±n>)`. `ucinewgame` beginnt wieder
  bei `UCI_Elo`. Buchzüge, Analyse (`infinite`) und `depth`/`nodes`-Suchen zählen nicht.
- **`Adapt Between Games`** (Standard aus): Mit `UCI_LimitStrength` pendelt sich SiCE über mehrere
  Partien auf eine Stärke ein, die zu dir passt. Nach einer gewonnenen Partie ist die nächste 50 Elo
  schwächer, nach einer verlorenen 50 Elo stärker, nach einem Remis gleich (800–2800). Während einer
  Partie ändert sich die Stärke nicht. Sie steht in `StrengthFile` (eine Zeile: `UCI_Elo`, angepasste
  Elo, Partien) im Arbeitsverzeichnis und gehört zu dem `UCI_Elo`, das du gesetzt hast: Mit einem
  anderen `UCI_Elo` beginnt SiCE wieder dort. Zum Neuanfang lösche die Datei. Nach einer gezählten
  Partie meldet SiCE `strength between games: SiCE won, next game elo 1450 (UCI_Elo 1500, games 1)`.
  - Konsole: Matt, Remis und eine Aufgabe von SiCE zählen, aber nicht `force`, Vorgabepartien und
    Endspieltraining. XBoard: Es zählt das Ergebnis, das die Oberfläche sendet.
  - UCI: Die Oberfläche teilt SiCE das Ergebnis nicht mit. Bei `ucinewgame` oder `quit` entnimmt
    SiCE es seiner letzten Suche: Matt oder eine Bewertung von mindestens ±5,00. Sonst, und in
    Partien mit weniger als 5 Zügen von SiCE, ändert sich nichts. Ein Verlust durch Zeit oder eine
    Aufgabe in unklarer Stellung wird nicht erkannt.
  - Zusammen mit `Adaptive Strength` beginnt jede Partie bei der angepassten Elo und schwankt um sie.
  - Gib jedem SiCE ein eigenes `StrengthFile`, wenn mehrere gleichzeitig laufen.
- **`NpsLimit`:** begrenzt die Knoten pro Sekunde (ab Wurzeltiefe 2; die Suche läuft dann in einem
  Thread). Mit Uhr (`wtime`/`btime`) bricht SiCE dann auch mitten in einer Suchtiefe ab, wenn die
  geplante Zeit verbraucht ist, damit schwache Stufen ihre Uhr nicht verbrennen: Ohne Inkrement
  planen sie etwa 1/30 der Restzeit je Zug. **`EvalBlur`:** addiert zur Bewertung eine wiederholbare
  Abweichung zwischen −EvalBlur/2 und +EvalBlur/2, abhängig von Stellung und Partie-Startwert
  (`RandomSeed`); `eval` zeigt sie.
- **`SearchSkill`** (0–10) schaltet Suchtechniken von oben her ab, wie in Rodent IV: unter 8 kein
  Reverse Futility Pruning, unter 7 keine Aspiration Windows, unter 6 kein Late Move Pruning, unter 5
  kein Futility- und SEE-Pruning, unter 4 kein Razoring, unter 3 keine Late Move Reductions, unter 2
  kein Nullzug, bei 0 auch keine Abschneidungen aus der Transpositionstabelle.
- **`Selectivity`** (Rodent-Standard 175) skaliert die Late Move Reductions; ruhige Züge, deren
  History-Wert mindestens (Selectivity − 100) % des Maximums erreicht, werden nie beschnitten oder
  verkürzt.
- **`SlowMover`** skaliert die Bedenkzeit, **`Contempt`** den Wert eines Remis. Bei weniger als 1,5
  Sekunden Restzeit plant SiCE kürzere Züge (bis zur halben normalen Zeit) und hält eine Reserve,
  damit es in Bullet-Partien nicht auf Zeit verliert.
- **`Skill Level`** (0–20, Standard 20 = aus) schwächt SiCE auf andere Weise als `UCI_Elo`: Es
  durchsucht mindestens 4 Varianten bis Tiefe 1 + Level und wählt dann eine zufällig aus, die
  besseren umso eher, je höher das Level (Formel von Stockfish 11). Die Fehler wirken natürlicher
  als mit `EvalBlur`; Matts werden nie vergeben. Es lässt sich mit `UCI_LimitStrength` kombinieren.
  Grober Anhaltspunkt aus Selbstspiel bei 6 s + 0,06 s: Level 18 ist etwa 380 Elo schwächer als
  volle Stärke, Level 10 verliert fast jede Partie dagegen.
- **`Taunting`** (Standard false): Nach jeder Suche kommentiert SiCE die Partie mit einer
  `info string`-Zeile, abhängig von seiner Bewertung, der Änderung seit seinem letzten Zug (ein
  großer Sprung gilt als Patzer) und davon, ob es schlägt. Reine Unterhaltung, am Spiel ändert sich
  nichts.
- **Wiederholungen:** Die Suche erkennt früh, wenn ein einziger Zug eine Stellung wiederholen kann,
  und bewertet eine erzwungene Wiederholung so ein paar Halbzüge früher als Remis. Eine Stellung, die
  zuvor erst einmal in der Partie vorkam, zählt noch nicht als Remis, weil der Gegner abweichen kann;
  das dritte Auftreten zählt.
- **`Variety`** (0–100 cp, Standard 0): Jeder Wurzelzug bekommt für die Suche einen zufälligen Bonus
  von bis zu `Variety` cp, sodass SiCE unter fast gleich guten Zügen variiert, auch nach dem Buch.
  Züge, die Material verlieren, werden nicht gewählt; die gezeigte Bewertung enthält den Bonus nicht.
  Mit `RandomSeed` wiederholbar. Nur mit `MultiPV` 1 und nicht im MCTS-Modus. 10–20 ist ein guter
  Bereich.
- **`Armageddon`:** `White Must Win` oder `Black Must Win` macht jedes Remis (Wiederholung,
  50-Züge-Regel, zu wenig Material, Patt) für die Seite, die gewinnen muss, −3000 cp wert und für die
  andere +3000 cp; `Contempt` wird dann ignoriert. `Off` (Standard) spielt normales Schach.
- **Gegner:** Mit `UCI_RatingAdv` oder einer Elo in `UCI_Opponent` (bei begrenzter Stärke mit
  `UCI_Elo` verglichen, sonst mit 2800) addiert SiCE je 10 Elo Vorsprung 1 cp Contempt, höchstens
  ±50 cp: Gegen schwächere Gegner meidet es Remis, gegen stärkere nimmt es sie eher an. Es meldet
  `info string opponent: rating advantage <a> contempt <±c>`.

Eichung (ohne die zufällige Streuung):

| Elo | NpsLimit | EvalBlur | Buchtiefe (Halbzüge) |
| --: | --: | --: | --: |
| 800 | 14 | 940 | 0 |
| 900 | 17 | 795 | 0 |
| 1000 | 20 | 650 | 0 |
| 1100 | 28 | 505 | 0 |
| 1200 | 38 | 360 | 0 |
| 1300 | 60 | 230 | 0 |
| 1400 | 96 | 100 | 0 |
| 1500 | 171 | 0 | 0 |
| 1600 | 2 800 | 0 | 7 |
| 1700 | 4 233 | 0 | 10 |
| 1800 | 6 400 | 0 | 16 |
| 1900 | 8 466 | 0 | 21 |
| 2000 | 11 200 | 0 | 28 |
| 2100 | 14 778 | 0 | 37 |
| 2200 | 19 500 | 0 | 49 |
| 2300 | 28 102 | 0 | 71 |
| 2400 | 40 500 | 0 | 103 |
| 2500 | 59 017 | 0 | 151 |
| 2600 | 86 000 | 0 | 220 |
| 2700 | 136 294 | 0 | unbegrenzt |
| 2800 | 216 000 | 0 | unbegrenzt |

Gemessen mit Version 0.3.68 und dieser Tabelle bei 10 s + 0,1 s, 200 Partien je Stufe gegen
Stockfish 19 mit `UCI_Elo` (Stufe 1200 gegen dessen niedrigste Stufe, 1320); der 95-%-Fehler ist
etwa ±50 Elo:

| Stufe | 1200 | 1400 | 1600 | 1800 | 2000 | 2200 | 2400 | 2600 |
| -- | --: | --: | --: | --: | --: | --: | --: | --: |
| Gemessen | 1181 | 1416 | 1539 | 1776 | 2021 | 2193 | 2456 | 2653 |

Die Stufen unter 1200 und über 2600 wurden nicht selbst gemessen. Mit mehr Zeit je Zug spielen die
Stufen stärker als ihre Zahl, weil die Geschwindigkeit begrenzt ist, nicht die Knotenzahl je Zug.

## Die Elo-Stufen eichen

`tools/elo-calibration/elo_calibrate.py` misst, wie stark die `UCI_Elo`-Stufen wirklich spielen.
Es braucht Python 3 und fastchess oder cutechess-cli im `PATH` und lässt SiCE auf jeder Stufe gegen
Vergleichsengines mit bekannter Wertung spielen (zum Beispiel CCRL-Werte aus der Konkurrenzliste):

```sh
python3 tools/elo-calibration/elo_calibrate.py --sice build/sice \
    --opponent "Laser 1.7=/opt/engines/laser:3337" \
    --opponent "Texel 1.07=/opt/engines/texel:3186" \
    --levels 1200,1600,2000 --games 200 --tc 10+0.1 \
    --openings openings.epd --concurrency 4 --out calibration.md
```

- `--opponent "name=command:elo"` (mehrfach möglich): Vergleichsengine und ihre Wertung. Wähle
  Gegner nahe an den gemessenen Stufen; 0 % oder 100 % Punkte geben nur eine Schranke.
- `--levels`, `--games` (je Stufe und Gegner), `--tc`, `--openings` (`.epd` oder `.pgn`, jede
  Eröffnung mit beiden Farben), `--concurrency`, `--threads`, `--sice-option name=value`.
- `--runner auto|fastchess|cutechess`, `--workdir` (PGN-Dateien und Protokolle, Standard
  `elo-calibration/`), `--reuse` (fertige Matches behalten), `--dry-run` (nur die Befehle
  ausgeben), `--max-deviation` (Toleranz, Standard 200 wie in der Spezifikation).

Der Bericht nennt je Stufe die Partien, die Punkte, die gemessene Leistung (Maximum Likelihood über
alle Gegner) mit 95-%-Fehler, die Abweichung von der verlangten Elo und ob sie in der Toleranz
liegt; dann die Ergebnisse je Gegner und eine lineare Anpassung `measured = a · UCI_Elo + b` mit
einer Tabelle der `UCI_Elo`-Einstellung für eine gewünschte Stärke. SiCE selbst wird nicht geändert.
