<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Tuner-DE)

`tuner` is a separate program (build target `tuner`, not part of `sice`). It tunes the
evaluation parameters with the Texel method on positions with known game results and writes the
result as a personality profile that `PersonalityFile` can load.

```
tuner --data <file> --out <file> [--method local|adagrad] [--iterations <n>] [--epochs <n>]
      [--rate <x>] [--params <list>] [--threads <n>] [--lambda <x>]
```

| Argument | Effect |
| :-- | :-- |
| `--data <file>` | Training data, one position per line: `<FEN> c9 "1-0";`, `"0-1";` or `"1/2-1/2";`, optionally followed by the search score `ce <n>;`. Invalid lines are counted and skipped. |
| `--out <file>` | Result file, lines `setoption name <Parameter> value <n>` (Rodent names). |
| `--method <m>` | `local` (default): local search, each parameter ±step. `adagrad`: gradient descent (see below), much faster on large data. |
| `--iterations <n>` | `local`: passes over all parameters; `adagrad`: linearisations (default 10). |
| `--epochs <n>` | `adagrad` only: gradient steps per linearisation (default 200). |
| `--rate <x>` | `adagrad` only: learning rate in parameter units (default 2.0); halved when an iteration does not lower the error. |
| `--params <list>` | Comma separated parameter names (profile names such as `PawnValueMg` or internal names such as `N_ATT1`). Default: all evaluated parameters except the weights. |
| `--threads <n>` | Threads for the error computation (default: all cores). |
| `--lambda <x>` | Share of the game result in the target, 0 to 1 (default 1: game result only), see below. |
| `--help` | Usage. |

Without `--data` or `--out` the tuner prints an error and the usage and exits with code 2.
It first fits the scaling constant K, then prints `Error before`, one line per iteration and
`Error after`.

**Adagrad:** each iteration takes the quiet end positions of the quiescence search of all
training positions, measures how much each parameter changes their evaluation, runs
`--epochs` Adagrad steps on this linear model and then checks the rounded parameters with the
real error. A change is kept only if the real error goes down. Example on 20 000 positions
with one thread: one `local` pass took 10 s and lowered the error from 0.0912 to 0.0900, one
`adagrad` iteration took 3 s and reached 0.0858.

**Mixed target:** a single game result says little about one position of the game. With
`--lambda <x>` the tuner learns from x · game result + (1 − x) · win rate of the search score.
The search score is the operation `ce <n>;` that `datagen` writes (centipawns, side to move).
Its win rate comes from the same curve and constant K that the tuner uses for the evaluation;
K itself is always fitted to the game results. Positions without `ce` keep the game result as
their target; if no position has one, the tuner stops with exit code 1. `Error before` and
`Error after` refer to the mixed target, so compare them only between runs with the same
`--lambda`.

**Memory:** the tuner keeps each training position as its FEN line and sets up the board only
while it evaluates it, block by block. 3.35 million positions need about 0.7 GB with
`--method adagrad`, so several million positions fit on an ordinary computer.

## Training data from self-play

`datagen <out> <games> [depth <n>] [random <plies>] [seed <n>] [threads <n>]` (UCI mode, console mode or
`sice datagen …`) plays self-play games and writes training data for the tuner:

- Each game starts with `random` (default 8) random legal moves, then both sides search to
  `depth` (default 6). `seed` (default 1) makes the openings reproducible.
- From ply 16 on, every quiet position (not in check, best move neither capture nor
  promotion, score below 20 pawns) is written as `<FEN> c9 "<result>"; ce <score>;` with the game result and the
  search score in centipawns from the side to move.
- A game ends by the rules (mate, stalemate, 50 moves, repetition, insufficient material),
  after 400 plies (draw) or by adjudication: 4 plies with a score of at least 15 pawns for one
  side (win), or from ply 80 on 12 plies within ±0.10 (draw).
- A game also ends as soon as the tablebases know the result: with `SyzygyPath` set, at the size
  of the largest table (at most `SyzygyProbeLimit` pieces), otherwise through the built-in
  bitbases at 3 pieces, or at 4 pieces without pawns. Wins that the 50-move rule prevents count as draws with Syzygy (unless
  `Syzygy50MoveRule` is off); the bitbases do not know this rule. `SyzygyProbeLimit` 0 and
  `Bitbases` off switch this off.
- Without Syzygy, SiCE computes each bitbase when a game first needs it. That takes up to about
  10 seconds per material and can dominate short runs; use Syzygy or switch `Bitbases` off there.
  Tables with 4 pieces and pawns would take up to 90 seconds each, so `datagen` does not use them.
- `threads <n>` (default 1, up to 256) plays n games at the same time. The file is the same for
  every n. Each of these games has a hash table of `Hash` MB, so n × `Hash` MB are needed.
- The current options apply (`Hash`, `Threads`, evaluation parameters, profile). `Threads` is the
  number of search threads per game; leave it at 1, because only then the data is reproducible.
  The search itself does not use the built-in bitbases.
- Progress every 10 games: `info string datagen: games <n> positions <n> (+w =d -l)`, at the end
  `info string datagen: tablebase results <n> (syzygy <n>, bitbases <n>)` (games that the tables
  decided) and `info string datagen: wrote <out> games <n> positions <n> time <ms> ms`. Exit code 1 if the
  file cannot be written, 2 for invalid arguments.

```
sice datagen data.epd 2000 depth 8 threads 8 --syzygy /path/to/syzygy
tuner --data data.epd --out tuned.txt --method adagrad --lambda 0.7
```
