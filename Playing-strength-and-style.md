<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Spielstärke-und-Stil)

Without a profile and with `UCI_LimitStrength` = false SiCE plays at full strength.

- **`UCI_LimitStrength` + `UCI_Elo`:** the Elo sets `NpsLimit`, `EvalBlur` and the book depth
  together. The values come from the table *Calibration* below, which was fitted to games against
  Stockfish with limited strength. Between two rows the speed grows geometrically and the noise
  linearly. Book depth = NpsLimit · 256 / 100000 plies (unlimited above 100000 nps).
  Before the speed is computed, the Elo is scattered randomly by up to ±25 (reproducible with
  `RandomSeed`). While the limit is on, the `NpsLimit` and `EvalBlur` options are not used.
  Setting `UCI_Elo` or `UCI_LimitStrength` prints the effective values:
  `info string strength: elo <e> nps <n> blur <b> bookdepth <d>` (`elo full` without limit).
- **`SimulateThinkingTime`** (default on): with `UCI_LimitStrength` and a clock (`wtime`/`btime`)
  SiCE spreads its time like a human opponent. Forced moves, book moves and obvious recaptures come
  after 10–30 % of the planned time (a recapture whose search is still busy after up to 60 %), other
  moves after at least 50–100 %. A difficult decision, where the best move keeps changing or several
  moves are almost equally good, takes up to 75 % of the planned time longer, but never in time
  trouble or beyond the hard limit. `stop` ends the wait at once.
  No effect with full strength, `movetime`, `depth`, `nodes` or `infinite`, also if a clock is given too.
- **Human errors** (`HumanErrors`, default off; `MoveError`, `BlunderError`, `BlunderPercent`):
  weaker levels should miss positional ideas and blunder now and then instead of playing
  randomly. With `UCI_LimitStrength` and `HumanErrors`, below 2200 Elo (b = 2200 − Elo):
  - *Knowledge loss:* all evaluation terms except material and piece-square tables are scaled
    to 100 − b · 60 / 1400 % (at least 40 %, e.g. 58 % at 1200 Elo).
  - *Error window:* `MoveError` = min(b / 14, 100) cp, `BlunderError` = min(b / 3, 450) cp,
    `BlunderPercent` = min(b / 100, 14) %. For each move SiCE searches at least 4 lines; each
    line gets a random error between 0 and the window (`BlunderError` with probability
    `BlunderPercent`, else `MoveError`), and the line with the highest sum is played. So a
    weaker move is only played if it lies within the window; never when a mate is on the
    board. The choice is reproducible with `RandomSeed`.
  - *Time trouble:* with a clock (`wtime`/`btime`) and `HumanErrors`, the errors grow when SiCE's
    own time runs low. Below a reserve of 30 s (remaining time plus 10 increments), `MoveError`
    rises linearly to twice and `BlunderPercent` to three times its value at 0 s. With fewer than
    30 moves to the next time control (`movestogo`) the remaining time counts 30 / `movestogo`
    times. With 3 s or more increment there is no time trouble. In time
    trouble SiCE reports `info string time trouble: moveerror <m> blunderpercent <p>`. Measured
    against the same level without this effect, both sides in full time trouble for the whole
    game (300 games each): about −120 Elo at 800, −115 at 1200, −55 at 1600 and −30 at 2000
    (each ±35 to ±40, so the value at 2000 is within the margin of error).
  `MoveError`, `BlunderError` and `BlunderPercent` above 0 replace the values from the Elo and
  also work without `UCI_LimitStrength` (e.g. in a profile); time trouble does not change a
  `MoveError` or `BlunderPercent` set this way. The strength line then also shows
  `knowledge <k> moveerror <m> blundererror <b> blunderpercent <p>`. `eval`, `bench`, `hint`,
  `why`, `train` and `montecarlo` always use the full evaluation. The calibration of the Elo levels
  holds without `HumanErrors`; with it the levels play somewhat weaker.
- **`Adaptive Strength`** (default off): with `UCI_LimitStrength`, the strength follows the game.
  After each of SiCE's own searched moves with a clock or `movetime`, a score above +150 cp
  lowers the Elo by 50, a score below −150 cp raises it by 50, and otherwise the Elo moves 25
  back towards `UCI_Elo`. The change stays within ±600 Elo (and 800–2800) and is reported with
  the next `go` as
  `info string adaptive strength: score <cp> elo <elo> (offset <±n>)`. `ucinewgame` starts again
  at `UCI_Elo`. Book moves, analysis (`infinite`) and `depth`/`nodes` searches do not count.
- **`Adapt Between Games`** (default off): with `UCI_LimitStrength`, SiCE settles over several games
  at a strength that suits you. After a game it won, the next one is 50 Elo weaker, after a loss
  50 Elo stronger, after a draw the same (800–2800). The strength does not change during a game.
  It is kept in `StrengthFile` (one line: `UCI_Elo`, adapted Elo, games) in the working directory
  and belongs to the `UCI_Elo` you set: with another `UCI_Elo` SiCE starts again there. To start
  over, delete the file. After a counted game SiCE reports
  `strength between games: SiCE won, next game elo 1450 (UCI_Elo 1500, games 1)`.
  - Console: mate, draws and SiCE's resignation count, but not `force`, odds games and endgame
    training. XBoard: the result sent by the GUI counts.
  - UCI: the GUI does not tell SiCE the result. At `ucinewgame` or `quit` SiCE takes it from its
    last search: mate, or a score of at least ±5.00. Otherwise, and in games with fewer than 5 moves
    by SiCE, nothing changes. A loss on time or a resignation in an unclear position is not seen.
  - With `Adaptive Strength` as well, each game starts at the adapted Elo and varies around it.
  - Give each SiCE its own `StrengthFile` if several run at the same time.
- **`NpsLimit`:** limits the nodes per second (from root depth 2 on; the search then runs on one
  thread). With a clock (`wtime`/`btime`) SiCE then also stops in the middle of a search depth
  when the planned time is used up, so that weak levels do not burn their clock: without an
  increment they plan about 1/30 of the remaining time per move. **`EvalBlur`:** adds a reproducible offset between −EvalBlur/2 and +EvalBlur/2 to
  the evaluation, depending on the position and the game seed (`RandomSeed`); `eval` shows it.
- **`SearchSkill`** (0–10) switches search techniques off from the top, as in Rodent IV:
  below 8 no reverse futility pruning, below 7 no aspiration windows, below 6 no late move
  pruning, below 5 no futility and SEE pruning, below 4 no razoring, below 3 no late move
  reductions, below 2 no null move, 0 also no transposition table cutoffs.
- **`Selectivity`** (Rodent default 175) scales the late move reductions; quiet moves whose
  history score is at least (Selectivity − 100) % of the maximum are never pruned or reduced.
- **`SlowMover`** scales the thinking time, **`Contempt`** the value of a draw. With less than
  1.5 seconds left SiCE plans shorter moves (down to half the normal time) and keeps a reserve,
  so that it does not lose on time in bullet games.
- **`Skill Level`** (0–20, default 20 = off) weakens SiCE in another way than `UCI_Elo`: it
  searches at least 4 lines to depth 1 + level and then picks one at random, preferring the
  better ones the higher the level (formula of Stockfish 11). The mistakes look more natural
  than with `EvalBlur`; mates are never given away. It can be combined with `UCI_LimitStrength`.
  Rough guide from self-play at 6 s + 0.06 s: level 18 is about 380 Elo weaker than full
  strength, level 10 loses almost every game against it.
- **`Taunting`** (default false): after each search SiCE comments on the game with an
  `info string` line, depending on its score, the change since its last move (a big jump reads
  as a blunder) and whether it captures. Pure entertainment, it does not change the play.
- **Repetitions:** the search recognises early when a single move can repeat a position, so a
  forced repetition is scored as a draw a few plies sooner. A position that occurred only once
  earlier in the game does not count as a draw yet, because the opponent can still deviate; the
  third occurrence does.
- **`Variety`** (0–100 cp, default 0): each root move gets a random bonus of up to `Variety` cp
  for the search, so SiCE varies its play among nearly equal moves, also after the book. Moves
  that lose material are not chosen; the shown score excludes the bonus. Reproducible with
  `RandomSeed`. Only with `MultiPV` 1 and not in MCTS mode. 10–20 is a good range.
- **`Armageddon`:** `White Must Win` or `Black Must Win` makes every draw (repetition, 50-move
  rule, insufficient material, stalemate) worth −3000 cp for the side that must win and +3000 cp
  for the other side; `Contempt` is ignored then. `Off` (default) plays normal chess.
- **Opponent:** with `UCI_RatingAdv`, or an Elo in `UCI_Opponent` (compared with `UCI_Elo` when
  the strength is limited, else 2800), SiCE adds 1 cp contempt per 10 Elo advantage, at most
  ±50 cp: it avoids draws against weaker opponents and accepts them more readily against
  stronger ones. It reports `info string opponent: rating advantage <a> contempt <±c>`.

Calibration (without the random scatter):

| Elo | NpsLimit | EvalBlur | Book depth (plies) |
| --: | --: | --: | --: |
| 800 | 14 | 940 | 0 |
| 900 | 17 | 795 | 0 |
| 1000 | 20 | 650 | 0 |
| 1100 | 28 | 505 | 0 |
| 1200 | 38 | 360 | 0 |
| 1300 | 60 | 230 | 0 |
| 1400 | 96 | 100 | 0 |
| 1500 | 171 | 0 | 0 |
| 1600 | 2 800 | 0 | 7 |
| 1700 | 4 233 | 0 | 10 |
| 1800 | 6 400 | 0 | 16 |
| 1900 | 8 466 | 0 | 21 |
| 2000 | 11 200 | 0 | 28 |
| 2100 | 14 778 | 0 | 37 |
| 2200 | 19 500 | 0 | 49 |
| 2300 | 28 102 | 0 | 71 |
| 2400 | 40 500 | 0 | 103 |
| 2500 | 59 017 | 0 | 151 |
| 2600 | 86 000 | 0 | 220 |
| 2700 | 136 294 | 0 | unlimited |
| 2800 | 216 000 | 0 | unlimited |

Measured with version 0.3.68 and this table at 10 s + 0.1 s, 200 games per level against Stockfish 19
with `UCI_Elo` (level 1200 against its lowest level, 1320); the 95 % error is about ±50 Elo:

| Level | 1200 | 1400 | 1600 | 1800 | 2000 | 2200 | 2400 | 2600 |
| -- | --: | --: | --: | --: | --: | --: | --: | --: |
| Measured | 1181 | 1416 | 1539 | 1776 | 2021 | 2193 | 2456 | 2653 |

The levels below 1200 and above 2600 were not measured themselves. With more time per move the levels
play stronger than their number, because the speed is limited, not the number of nodes per move.

## Calibrating the Elo levels

`tools/elo-calibration/elo_calibrate.py` measures how strong the `UCI_Elo` levels really play.
It needs Python 3 and fastchess or cutechess-cli in `PATH` and plays SiCE at each level against
reference engines with a known rating (for example CCRL values from the competitor list):

```sh
python3 tools/elo-calibration/elo_calibrate.py --sice build/sice \
    --opponent "Laser 1.7=/opt/engines/laser:3337" \
    --opponent "Texel 1.07=/opt/engines/texel:3186" \
    --levels 1200,1600,2000 --games 200 --tc 10+0.1 \
    --openings openings.epd --concurrency 4 --out calibration.md
```

- `--opponent "name=command:elo"` (repeatable): reference engine and its rating. Choose
  opponents close to the measured levels; a score of 0 % or 100 % gives only a bound.
- `--levels`, `--games` (per level and opponent), `--tc`, `--openings` (`.epd` or `.pgn`, each
  opening with both colours), `--concurrency`, `--threads`, `--sice-option name=value`.
- `--runner auto|fastchess|cutechess`, `--workdir` (PGN files and logs, default
  `elo-calibration/`), `--reuse` (keep finished matches), `--dry-run` (print the commands only),
  `--max-deviation` (tolerance, default 200 as in the specification).

The report lists per level the games, score, measured performance (maximum likelihood over all
opponents) with a 95 % error, the deviation from the requested Elo and whether it is within the
tolerance; then the results per opponent and a linear fit `measured = a · UCI_Elo + b` with a
table of the `UCI_Elo` setting for a wanted strength. SiCE itself is not changed.
