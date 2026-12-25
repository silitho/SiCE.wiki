<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/UCI-Befehle)

SiCE implements the UCI protocol (April 2006): `uci`, `isready`, `ucinewgame`,
`position startpos|fen <FEN> [moves …]`, `go`, `stop`, `ponderhit`, `setoption`, `quit`.

`go` understands `wtime`, `btime`, `winc`, `binc`, `movestogo`, `movetime`, `depth`, `nodes`,
`mate`, `infinite`, `ponder` and `searchmoves`. `go mate <n>` starts the [mate solver](https://github.com/silitho/SiCE/wiki/Mate-solver).

When the input ends (end of file on stdin, e.g. `printf "uci\nposition startpos\ngo depth 5\n" | sice`),
a running search with a natural end (`depth`, `nodes`, `mate`, `movetime`, clock) is finished and
its `bestmove` printed before SiCE exits; a trailing `quit` is not needed. `go infinite` and
`go ponder` are stopped at end of input.

Extra commands, also in UCI mode:

| Command | Effect |
| :-- | :-- |
| `d` / `print` | Board, `Fen: …`, `Key: …` (Polyglot key, 16 hex digits), side to move. |
| `eval` | Static evaluation of the current position, broken down by term (see below). |
| `explain` | The current position in words, see [The `explain` command](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names#the-explain-command). |
| `perft <depth> [FEN]`, `divide <depth> [FEN]` | Move generator check on the current (or given) position. |
| `bench [depth]` | Benchmark, see [Benchmark](https://github.com/silitho/SiCE/wiki/Benchmark). |
| `speedtest [seconds]` | Nodes per second with 1 thread and with all threads, see [Speed test](https://github.com/silitho/SiCE/wiki/Speed-test). |
| `epd <file> [ms]` | EPD test suite, see [EPD test suites](https://github.com/silitho/SiCE/wiki/EPD-test-suites). |
| `makebook <pgn> <bin> […]` | Builds a Polyglot book from PGN games, see [Building a book from PGN](https://github.com/silitho/SiCE/wiki/Opening-book#building-a-book-from-pgn). |
| `annotate <pgn> <out> […]` | Comments the games of a PGN file, see [Analysis and annotation](https://github.com/silitho/SiCE/wiki/Console-mode#analysis-and-annotation). |
| `puzzles <pgn> <out> […]` | Training positions from the games of a PGN file as EPD, see [Puzzles from your games](https://github.com/silitho/SiCE/wiki/Console-mode#puzzles-from-your-games). |
| `datagen <out> <games> […]` | Self-play training data for the tuner, see [Training data from self-play](https://github.com/silitho/SiCE/wiki/Tuner#training-data-from-self-play). |
| `checkprofile <file>` | Checks a personality profile without loading it, see [Personality profiles](https://github.com/silitho/SiCE/wiki/Personality-profiles). |
| `fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` | Style fingerprint of a profile from self-play, see [Personality profiles](https://github.com/silitho/SiCE/wiki/Personality-profiles). |
| `playerstyle <pgn> <player> […]` | Playing style of a player and the most similar profiles, see [Style of a player](https://github.com/silitho/SiCE/wiki/Personality-profiles#style-of-a-player). |
| `montecarlo [games <n>] [depth <n>] [seed <n>]` | Monte Carlo analysis of the current position: SiCE plays `games` fast self-play games (default 100) at fixed `depth` (default 6) from it, choosing at random among moves within 0.25 pawns of the best one during the first 16 plies, and reports the win, draw and loss rates for the side to move and the eight most frequent continuations (three plies) with their results, e.g. `3...Nf6 4.Nc3 Bc5  5 games  +1 =3 -1  score 50.0 %`. Full strength, no book; `seed` (default 1) makes runs repeatable. A second opinion for unclear positions and opening lines, not a search mode (compare the option `Use MCTS`). |

Errors are reported as `info string …` and never stop the engine: unknown commands
(`info string unknown command: …`), unknown options (`info string unknown option: …`),
invalid values (`info string error: invalid value for …`), invalid FEN
(`info string error: invalid FEN`, the previous position stays; this includes FENs longer than
128 characters, a halfmove clock above 150, castling rights that do not match the position and an
en passant square on the wrong rank) and illegal moves in
`position … moves` (`info string error: illegal move …`, the moves before it are played).
