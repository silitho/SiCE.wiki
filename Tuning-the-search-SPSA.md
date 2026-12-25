<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Die-Suche-tunen-SPSA)

The search constants (pruning margins, reductions, depth limits, aspiration window) are UCI
options of their own, so that SPSA tuners can change them:

| Option | Default | Range | Used for |
| :-- | --: | :-- | :-- |
| `RazorBase`, `RazorDepth` | 198, 145 | 0–600, 0–400 | razoring margin = base + depth × value |
| `RfpMargin`, `RfpMaxDepth` | 84, 8 | 20–200, 3–12 | reverse futility pruning |
| `NmpBase`, `NmpDepthDiv`, `NmpEvalDiv`, `NmpVerifyDepth` | 4, 4, 208, 13 | 1–6, 2–8, 50–600, 6–20 | null move reduction and verification depth |
| `LmpBase`, `LmpMaxDepth` | 3, 8 | 0–10, 3–12 | late move pruning |
| `FutilityBase`, `FutilityDepth`, `FutilityMaxDepth` | 99, 102, 6 | 0–300, 30–250, 2–10 | futility pruning |
| `SeeQuietMargin`, `SeeNoisyMargin` | 59, 98 | 10–150, 30–250 | SEE pruning (per depth) |
| `LmrBase`, `LmrDivisor`, `LmrHistoryDiv` | 756, 2251, 5819 | 0–1500, 1000–4000, 2000–20000 | late move reductions (base and divisor in thousandths) |
| `AspDelta`, `AspDivisor` | 15, 53 | 5–50, 10–200 | aspiration window = delta + abs(score) / divisor |
| `ProbCutMargin`, `ProbCutImproving` | 192, 45 | 50–400, 0–150 | ProbCut: beta + margin, minus the second value when the eval is improving |

They are not listed by `uci` in the normal build (`setoption` still accepts them); a build with
`cmake -DSICE_TUNE=ON` lists them. `tune` (UCI, console or `sice tune`) prints them in the
OpenBench SPSA format `name, int, value, min, max, c_end, r_end`, which can be pasted into an
OpenBench SPSA test.

Without OpenBench, `tools/spsa/spsa.py` (Python 3 with `pip install chess`) runs SPSA itself
with a `SICE_TUNE` build:

```
python3 tools/spsa/spsa.py --engine build-tune/sice --iterations 2000 --pairs 4 --tc 5+0.05 \
    --concurrency 4 [--params RazorBase,LmrBase] [--state spsa_state.json]
```

Each iteration plays `--pairs` game pairs (both colours, random short openings) between two
copies whose constants are shifted in opposite directions, then moves the constants towards the
better copy. The state file is written after every iteration; starting again with it continues
the run. At the end the script prints `setoption name … value …` lines. A useful run needs many
thousand games (several hours to days); confirm the result with a match before using it.
The defaults above come from such a run with 1000 iterations, confirmed by 600 games against
the previous values.
