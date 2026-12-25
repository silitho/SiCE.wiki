<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Tuning-the-search-SPSA)

Die Konstanten der Suche (Beschneidungsgrenzen, Verkürzungen, Tiefengrenzen, Aspirationsfenster)
sind eigene UCI-Optionen, sodass SPSA-Tuner sie ändern können:

| Option | Standard | Bereich | Verwendet für |
| :-- | --: | :-- | :-- |
| `RazorBase`, `RazorDepth` | 198, 145 | 0–600, 0–400 | Razoring-Grenze = Basis + Tiefe × Wert |
| `RfpMargin`, `RfpMaxDepth` | 84, 8 | 20–200, 3–12 | Reverse Futility Pruning |
| `NmpBase`, `NmpDepthDiv`, `NmpEvalDiv`, `NmpVerifyDepth` | 4, 4, 208, 13 | 1–6, 2–8, 50–600, 6–20 | Nullzug-Verkürzung und Prüftiefe |
| `LmpBase`, `LmpMaxDepth` | 3, 8 | 0–10, 3–12 | Late Move Pruning |
| `FutilityBase`, `FutilityDepth`, `FutilityMaxDepth` | 99, 102, 6 | 0–300, 30–250, 2–10 | Futility Pruning |
| `SeeQuietMargin`, `SeeNoisyMargin` | 59, 98 | 10–150, 30–250 | SEE-Beschneidung (je Tiefe) |
| `LmrBase`, `LmrDivisor`, `LmrHistoryDiv` | 756, 2251, 5819 | 0–1500, 1000–4000, 2000–20000 | Late Move Reductions (Basis und Teiler in Tausendsteln) |
| `AspDelta`, `AspDivisor` | 15, 53 | 5–50, 10–200 | Aspirationsfenster = delta + abs(Bewertung) / Teiler |
| `ProbCutMargin`, `ProbCutImproving` | 192, 45 | 50–400, 0–150 | ProbCut: beta + Grenze, minus den zweiten Wert, wenn sich die Bewertung verbessert |

Der normale Build listet sie nicht in `uci` (`setoption` nimmt sie trotzdem an); ein Build mit
`cmake -DSICE_TUNE=ON` listet sie. `tune` (UCI, Konsole oder `sice tune`) gibt sie im
SPSA-Format von OpenBench `name, int, value, min, max, c_end, r_end` aus, das sich in einen
SPSA-Test von OpenBench einfügen lässt.

Ohne OpenBench führt `tools/spsa/spsa.py` (Python 3 mit `pip install chess`) SPSA selbst mit einem
`SICE_TUNE`-Build aus:

```
python3 tools/spsa/spsa.py --engine build-tune/sice --iterations 2000 --pairs 4 --tc 5+0.05 \
    --concurrency 4 [--params RazorBase,LmrBase] [--state spsa_state.json]
```

Jede Iteration spielt `--pairs` Partiepaare (beide Farben, zufällige kurze Eröffnungen) zwischen zwei
Kopien, deren Konstanten in entgegengesetzte Richtungen verschoben sind, und bewegt die Konstanten
dann zur besseren Kopie. Die Zustandsdatei wird nach jeder Iteration geschrieben; ein neuer Start
mit ihr setzt den Lauf fort. Am Ende gibt das Skript Zeilen `setoption name … value …` aus. Ein
brauchbarer Lauf braucht viele tausend Partien (mehrere Stunden bis Tage); bestätige das Ergebnis mit
einem Match, bevor du es verwendest. Die Standardwerte oben stammen aus einem solchen Lauf mit 1000
Iterationen, bestätigt durch 600 Partien gegen die früheren Werte.
