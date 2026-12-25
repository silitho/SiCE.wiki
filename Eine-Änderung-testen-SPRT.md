<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Testing-a-change-SPRT)

`tools/sprt/sprt.py` findet heraus, ob ein geändertes SiCE besser spielt als das alte. Statt einer
festen Zahl von Partien läuft ein sequentieller Wahrscheinlichkeitsverhältnistest (SPRT): Das Match
läuft, bis das Ergebnis klar ist. Klare Gewinne und Verluste enden früh, knappe Fälle dauern länger.
Es braucht Python 3 und [fastchess](https://github.com/Disservin/fastchess) (`--fastchess`, `PATH`
oder `tests/validation/tournaments/tools/fastchess/`), unter macOS oder Linux.

```sh
python3 tools/sprt/sprt.py start --new build/sice --base build-old/sice --name lmr
python3 tools/sprt/sprt.py status      # bisheriges Ergebnis
python3 tools/sprt/sprt.py stop        # anhalten, zum Beispiel um den Rechner freizugeben
python3 tools/sprt/sprt.py resume      # mit allen Ergebnissen weitermachen
```

Das Match läuft im Hintergrund und übersteht das Schließen des Terminals; unter macOS verhindert es
den Ruhezustand bei Untätigkeit. `status`, `stop` und `resume` nehmen den letzten Lauf oder den nach
dem Befehl angegebenen Ordner. Die Zahlen in `status` werden nach je 10 Partiepaaren aktualisiert.
Jeder Lauf hat einen eigenen Ordner `sprt/<name>_<time>/` mit Kopien beider Programme, den Partien
und `summary.txt` (von `status` geschrieben), sodass SiCE währenddessen neu gebaut werden kann.

| `--test` | Grenzen | Frage | Partien, wenn die Änderung elo0 oder elo1 wert ist / dazwischen |
| :-- | :-- | :-- | --: |
| `gain` (Standard) | [0, 10] | Ist die Änderung ein Gewinn? | etwa 6 400 / 10 500 |
| `small` | [0, 5] | Dasselbe für kleine Gewinne | etwa 25 600 / 41 900 |
| `noloss` | [−10, 0] | Kostet eine Vereinfachung nichts? | etwa 6 400 / 10 500 |

Die Grenzen sind normalisierte Elo, die nicht von der Remisquote abhängen. Die Partiezahlen sind
Mittelwerte aus der Theorie des Tests; eine Änderung weit außerhalb der Grenzen ist viel früher
entschieden. Beide Fehlerrisiken sind 5 % (`--alpha`, `--beta`): Eine Änderung im Wert `elo0` besteht
in 5 % der Tests, eine im Wert `elo1` fällt in 5 % durch. `PASSED` heißt, H1 (`elo1`) wurde
angenommen, `FAILED` H0 (`elo0`). Der am Testende gezeigte Elo-Wert ist nach einem frühen Bestehen zu
optimistisch; die Antwort des Tests ist nur bestanden oder durchgefallen. Brich einen Test nicht ab,
weil die Zahlen gut aussehen.

- `--elo0`, `--elo1`: eigene Grenzen. `--max-games` (Standard 20000): Dann endet der Test ohne
  Entscheidung; `resume --max-games <n>` macht weiter.
- `--tc` (Standard `6+0.06`), `--hash` (16), `--threads` (1), `--concurrency` (Standard: Zahl der
  schnellen Kerne), `--openings` (EPD, Standard `tools/sprt/openings.epd`; jede Eröffnung wird mit
  beiden Farben gespielt).
- `--option`, `--new-option`, `--base-option` `NAME=VALUE`: UCI-Optionen für beide oder eine Seite.
  So lässt sich dasselbe Programm mit einer anderen Einstellung gegen sich selbst testen.
- Partien werden abgeschätzt: Sieg, wenn beide Seiten 3 Züge lang mindestens 6 Bauern sehen, Remis
  ab Zug 40 nach 8 Zügen innerhalb von 0,1 Bauern. `--no-adjudication` spielt jede Partie zu Ende.
- `--wait` bleibt im Vordergrund. Exit-Code von `status` und `--wait`: 0 = bestanden, 1 =
  durchgefallen, 2 = unbrauchbar (Absturz, Hänger oder illegaler Zug), 3 = noch keine Entscheidung.
