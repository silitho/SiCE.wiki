<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/SiCE-starten)

```
sice [options] [command [arguments]]
```

Without a command SiCE waits silently for the first input line: `uci` starts the UCI protocol
(for GUIs), `xboard` the XBoard protocol (see [XBoard protocol](https://github.com/silitho/SiCE/wiki/XBoard-protocol)); any other
command starts the console mode.

| Option | Effect |
| :-- | :-- |
| `-h`, `--help` | Prints the usage and exits (code 0). |
| `-v`, `--version` | Prints `SiCE <version>` and exits (code 0). |
| `--hash <MB>` | Sets `Hash`. |
| `--threads <n>` | Sets `Threads`. |
| `--profile <file>` | Loads a personality profile, like `PersonalityFile`. |
| `--book <file>` | Sets `MainBookFile` and `OwnBook` = true. |
| `--syzygy <path>` | Sets `SyzygyPath`. |
| `--option "<name>=<value>"` | Sets any UCI option (name case-insensitive, may contain spaces, e.g. `--option "Move Overhead=100"`). Repeatable. For a button: `--option "Clear Hash"`. |
| `--config <file>` | Reads this startup file instead of `sice.ini` / `~/.sice.ini` (see [Startup file](https://github.com/silitho/SiCE/wiki/Starting-SiCE#startup-file-siceini)). If it cannot be read, SiCE exits with code 2. |
| `--no-ini` | Does not read the startup file (see [Startup file](https://github.com/silitho/SiCE/wiki/Starting-SiCE#startup-file-siceini)). |

| Command | Effect |
| :-- | :-- |
| `sice bench [depth]` | Benchmark: searches 34 fixed positions to the given depth (default 13), prints `Nodes:`, `NPS:`, `Time:` and exits. |
| `sice speedtest [seconds]` | Nodes per second with 1 thread and with all threads, see [Speed test](https://github.com/silitho/SiCE/wiki/Speed-test). Exit code 2 for wrong arguments. |
| `sice perft <depth> [FEN]` | Counts the leaf nodes of the legal move tree (move generator check). Ends with `Nodes: <n>`. |
| `sice divide <depth> [FEN]` | Like `perft`, plus one line `<move>: <n>` per root move. |
| `sice eval [FEN]` | Static evaluation by term (see [The `eval` command](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names#the-eval-command)); without FEN the start position. |
| `sice explain [FEN]` | The position in words (see [The `explain` command](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names#the-explain-command)); without FEN the start position. |
| `sice makebook <pgn> <bin> [plies <n>] [min <n>] [side white\|black\|both] [player <name>]` | Builds a Polyglot book from PGN games, see [Building a book from PGN](https://github.com/silitho/SiCE/wiki/Opening-book#building-a-book-from-pgn). Exit code 1 if nothing could be built, 2 for invalid arguments. |
| `sice annotate <pgn> <out> [time <ms>] [margin <cp>]` | Comments the games of a PGN file, see [Analysis and annotation](https://github.com/silitho/SiCE/wiki/Console-mode#analysis-and-annotation). Exit code 1 if nothing could be annotated, 2 for invalid arguments. |
| `sice puzzles <pgn> <out> [time <ms>] [margin <cp>]` | Writes training positions from the games of a PGN file as EPD, see [Puzzles from your games](https://github.com/silitho/SiCE/wiki/Console-mode#puzzles-from-your-games). Exit code 1 if no game could be used, 2 for invalid arguments. |
| `sice datagen <out> <games> [depth <n>] [random <plies>] [seed <n>] [threads <n>]` | Self-play training data for the tuner, see [Training data from self-play](https://github.com/silitho/SiCE/wiki/Tuner#training-data-from-self-play). |
| `sice checkprofile <file>` | Checks a personality profile without loading it, see [Personality profiles](https://github.com/silitho/SiCE/wiki/Personality-profiles). Exit code 0 if it has no problems, 1 otherwise. |
| `sice fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` | Style fingerprint of a profile from self-play, see [Personality profiles](https://github.com/silitho/SiCE/wiki/Personality-profiles). Exit code 0, 1 if the profile is missing, 2 for wrong arguments. |
| `sice playerstyle <pgn> <player> [positions <n>] [depth <n>]` | Playing style of a player and the most similar profiles, see [Style of a player](https://github.com/silitho/SiCE/wiki/Personality-profiles#style-of-a-player). Exit code 0, 1 if the file or a game of the player is missing, 2 for wrong arguments. |
| `sice tune` | Prints the tunable search constants in the OpenBench SPSA format, see [Tuning the search](https://github.com/silitho/SiCE/wiki/Tuning-the-search-SPSA). |
| `sice epd <file> [ms]` | EPD test suite: searches every position for `ms` milliseconds (default 1000), prints one line per position and `Solved: <n>/<total> (<p> %)`, see [EPD test suites](https://github.com/silitho/SiCE/wiki/EPD-test-suites). Exit code 1 if the file cannot be read or has no usable position. |

Rules:

- Options are applied from left to right; a later value overrides an earlier one. Then the
  command runs and SiCE exits.
- Values set with `--hash`, `--threads`, `--book`, `--syzygy` and `--option` become the defaults
  that `uci` reports. A GUI that sends its own `setoption` still overrides them.
- Problems with a value (unknown option, file not found, value clamped) are reported like
  `setoption` does (`info string …`) and SiCE goes on.
- A FEN may be given as one quoted argument or as several arguments:
  `sice eval "8/8/8/8/8/8/k7/4K2Q w - - 0 1"`.
- Exit codes: 0 success, 1 command failed (e.g. `info string error: invalid FEN`), 2 invalid call.
  An invalid call (unknown argument, missing value, number expected, unknown command) prints
  `error: <reason>` and `try 'sice --help'` on stderr and reads no input.

Examples:

```sh
sice --hash 256 --threads 4 --profile aggressive.txt          # start for a GUI with these settings
sice --book books/performance.bin --syzygy /data/syzygy       # with book and tablebases
sice --profile aggressive.txt eval "r1bqkbnr/pppp1ppp/2n5/4p3/4P3/5N2/PPPP1PPP/RNBQKB1R w KQkq - 2 3"
sice bench 10
```

A FEN whose castling field uses file letters (Shredder-FEN, e.g. `HFhf`) is read as Chess960.

## Startup file sice.ini

When SiCE starts it reads the first file it finds of `sice.ini` next to the program and
`~/.sice.ini` (Windows: `%USERPROFILE%\sice.ini`). Each line is `<Name> = <Value>` or
`setoption name <Name> value <Value>`; empty lines and lines starting with `;` or `#` are
ignored. Example:

```ini
; my SiCE defaults
Hash = 256
Threads = 4
SyzygyPath = /Users/me/syzygy
MainBookFile = books/main.bin
```

`sice.example.ini` in the main folder is a template with all options, their defaults and ranges.
Every setting in it is commented out and SiCE does not load it under this name: copy it to
`sice.ini` and remove the `;` in front of the settings you want to change. If `sice.ini` exists next
to the program, `~/.sice.ini` is not read, even if every line in `sice.ini` is commented out.

The values become the defaults that `uci` reports, like command line parameters. Command line
parameters are applied afterwards and win, and a `setoption` from the GUI wins over both.
Unknown options and unreadable lines give `info string warning: <file> line <n>: …`.
`--no-ini` skips the file (useful for tests and benchmarks); `--help` and `--version` never read it.

`--config <file>` reads the given file instead, for example to keep several setups side by side
(`sice --config tal.ini`, `sice --config analysis.ini`). The automatic search is then skipped. If
the file cannot be read, SiCE prints `error: cannot read config file <file>` and exits with code 2.
