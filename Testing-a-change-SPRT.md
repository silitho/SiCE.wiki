<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Eine-Änderung-testen-SPRT)

`tools/sprt/sprt.py` finds out whether a changed SiCE plays better than the old one. Instead of
a fixed number of games it runs a sequential probability ratio test (SPRT): the match goes on
until the result is clear. Clear gains and losses end early, close calls take longer. It needs
Python 3 and [fastchess](https://github.com/Disservin/fastchess) (`--fastchess`, `PATH` or
`tests/validation/tournaments/tools/fastchess/`), on macOS or Linux.

```sh
python3 tools/sprt/sprt.py start --new build/sice --base build-old/sice --name lmr
python3 tools/sprt/sprt.py status      # result so far
python3 tools/sprt/sprt.py stop        # pause, for example to free the computer
python3 tools/sprt/sprt.py resume      # continue with all results
```

The match runs in the background and survives closing the terminal; on macOS it keeps the
computer from idle sleep. `status`, `stop` and `resume` use the latest run or the folder given
after the command. The numbers in `status` are updated after every 10 game pairs. Every run has its own folder `sprt/<name>_<time>/` with copies of both
programs, the games and `summary.txt` (written by `status`), so SiCE can be rebuilt meanwhile.

| `--test` | Bounds | Question | Games if the change is worth elo0 or elo1 / in between |
| :-- | :-- | :-- | --: |
| `gain` (default) | [0, 10] | Is the change a gain? | about 6 400 / 10 500 |
| `small` | [0, 5] | The same for small gains | about 25 600 / 41 900 |
| `noloss` | [−10, 0] | Does a simplification cost nothing? | about 6 400 / 10 500 |

The bounds are normalized Elo, which does not depend on the draw rate. The games are averages
from the theory of the test; a change well outside the bounds is decided much sooner. Both
error risks are 5 % (`--alpha`, `--beta`): a change worth `elo0` passes in 5 % of the tests, a
change worth `elo1` fails in 5 %. `PASSED` means that H1 (`elo1`) was accepted, `FAILED` that H0
(`elo0`) was. The Elo value shown at the end of a test is too optimistic after an early pass;
the answer of the test is only passed or failed. Do not stop a test because the numbers look good.

- `--elo0`, `--elo1`: own bounds. `--max-games` (default 20000): then the test ends without a
  decision; `resume --max-games <n>` goes on.
- `--tc` (default `6+0.06`), `--hash` (16), `--threads` (1), `--concurrency` (default: number of
  fast cores), `--openings` (EPD, default `tools/sprt/openings.epd`; each opening is played with
  both colours).
- `--option`, `--new-option`, `--base-option` `NAME=VALUE`: UCI options for both or one side. The
  same program can so be tested against itself with another setting.
- Games are adjudicated: a win when both sides see at least 6 pawns for 3 moves, a draw from
  move 40 on after 8 moves within 0.1 pawns. `--no-adjudication` plays every game to its end.
- `--wait` stays in the foreground. Exit code of `status` and `--wait`: 0 = passed, 1 = failed,
  2 = not usable (crash, hang or illegal move), 3 = no decision yet.
