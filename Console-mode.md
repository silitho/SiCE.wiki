<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Konsolenmodus)

If the first input line is not `uci`, SiCE starts in console mode for playing without a GUI.
After every move the board is shown; SiCE answers automatically (it plays Black after `new`).

| Command | Effect |
| :-- | :-- |
| `new` | New game from the start position, SiCE plays Black. |
| `new odds queen\|rook\|knight\|pawn` | Odds game: SiCE plays Black without its queen, the rook on a8, the knight on b8 or the pawn on f7 (short forms `q`, `r`, `n`, `p`). It plays for a win with extra contempt (+150, +100, +60, +20 cp) for this game; a plain `new` ends it. |
| `new endgame <pieces>` | Endgame training from a random position, e.g. `new endgame KRK`. You play White, SiCE defends; see [Endgame training](https://github.com/silitho/SiCE/wiki/Console-mode#endgame-training). |
| `train on\|off [ms <n>] [margin <cp>]` | Training mode: after each of your moves SiCE checks it at full strength (`ms` search time, default 1000) and, if it is at least `margin` cp (default 100) worse than the best move, reports `Training: this move loses about 1.25 pawns …` without telling the better move. Then `undo` takes the move back and `continue` lets SiCE answer. `train` alone shows the settings. |
| `why [<move>]` | Explains a move: SiCE searches the position before the move (the last played move if none is given, otherwise `<move>` in the current position), compares it with its best move and lists the evaluation terms that differ most at the end of both lines, e.g. `Best: Nc6 +0.71, Nf6: +0.10 (side to move's view)` and `Difference at the end of both lines: Material +1.02, Piece-square tables -0.64, …` (positive values favour the best move). Search depth or time as set with `level` (half the time). If no term differs by 0.05 or more, the difference comes from tactics. If one of the moves leads to mate, SiCE shows that line instead, e.g. `After Ke8 comes mate in 2: Qg8+ Rf8 Bg6#`. If SiCE rates your move at least as high as its own choice, it says `SiCE finds nothing better than <move>.` |
| `<move>` | Your move in SAN (`Nf3`, `exd5`, `O-O`, `e8=Q`) or UCI (`g1f3`). An illegal move is rejected with `Illegal move: <input>`. |
| `undo` | Takes back the last half move (twice to take back your move and SiCE's answer). |
| `fen [<FEN>]` | Shows the current FEN or sets a new position. |
| `go` | SiCE plays the side to move and keeps playing that side. |
| `level <seconds>` / `level depth <n>` | Thinking time per move (default 3 s) or fixed depth. |
| `d` / `print` | Board, `Fen: …`, `Key: …` (Polyglot key) and side to move. |
| `flip` | Shows the board from the other side (rank 1 on top). |
| `unicode on` / `unicode off` | Unicode chess symbols instead of letters. |
| `profile <file>` | Loads a Rodent personality profile (like `PersonalityFile`). |
| `force` | SiCE stops moving automatically; you enter the moves of both sides. `go` ends it. |
| `hint` | Move suggestion for the side to move, e.g. `Hint: Nf3 (g1f3), score +0.35, depth 15` (from the book: `Hint: e4 (e2e4, book)`). Uses the current `level`; the move is not played. |
| `hint 1`, `hint 2`, `hint 3` | The same hint in stages: the theme, the piece, the move, see [Hints in stages](https://github.com/silitho/SiCE/wiki/Console-mode#hints-in-stages). |
| `book` | Book moves of the current position from both books with weight and share, see [Opening book](https://github.com/silitho/SiCE/wiki/Opening-book). No search, no move is played. |
| `opening` | ECO code and name of the opening of this game, e.g. `Opening: C65 Ruy Lopez: Berlin Defense`. SiCE also shows this line below the board whenever the opening changes. The position counts, so transpositions are recognised. No names in Chess960. |
| `explain` | Describes the current position in short sentences: who is better and why, see [The `explain` command](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names#the-explain-command). |
| `threat` | What the opponent would play if it were their turn, e.g. `Threat: Qxf7# (h5f7), score #1, line Qxf7#`. The score is from the opponent's view (`+` is good for them), the line has up to 8 half-moves. Uses the current `level` and full strength, even with `UCI_LimitStrength`; the game does not change. If you are in check, there is no search, because you must answer the check first. |
| `savegame <file>` | Appends the game to a PGN file, with the tags `Event`, `Site`, `Date`, `Round`, `White`, `Black`, `Result`, with a loaded profile `SiCEProfile` (its file name), with `UCI_LimitStrength` `SiCEElo` for odds games or games from a FEN `SetUp` and `FEN`, and `ECO` and `Opening` if the opening has a name. After a resignation or an agreed draw the PGN has that result; a running game is saved with result `*`. |
| `loadgame <file> [n]` | Sets up game `n` (default 1) of a PGN file with all its moves, to continue playing or to step back with `undo`. SiCE is in `force` mode afterwards; `go` lets it play the side to move. |
| `autosave <file>` / `autosave off` | Appends every finished game to the PGN file, also after a resignation or an agreed draw. `autosave` alone shows the setting. |
| `draw` | Offers a draw. SiCE accepts if its last score is not better than a draw for it (−`Contempt`), or if it has offered a draw itself just before. |
| `analyze` | Endless search with one line per iteration, see [Analysis and annotation](https://github.com/silitho/SiCE/wiki/Console-mode#analysis-and-annotation). |
| `annotate <pgn> <out> [time <ms>] [margin <cp>]` | Comments the games of a PGN file, see [Analysis and annotation](https://github.com/silitho/SiCE/wiki/Console-mode#analysis-and-annotation). |
| `puzzles <pgn> <out> [time <ms>] [margin <cp>]` | Training positions from the games of a PGN file as EPD, see [Puzzles from your games](https://github.com/silitho/SiCE/wiki/Console-mode#puzzles-from-your-games). |
| `eval`, `perft`, `divide`, `bench`, `speedtest`, `epd`, `makebook`, `annotate`, `puzzles`, `datagen`, `checkprofile`, `fingerprint`, `playerstyle`, `montecarlo` | Tools, as in UCI mode. |
| `uci` | Switches to the UCI protocol. |
| `help` | Lists all commands. |
| `quit` | Exits. |

The board uses `KQRBNP` for White, `kqrbnp` for Black and `.` for empty squares, ranks 8 to 1
from top to bottom. The end of the game is reported as `Result: 1-0`, `0-1` or `1/2-1/2`
with the reason (mate, stalemate, 50-move rule, insufficient material, threefold repetition).
With `Can resign` SiCE resigns lost games (`SiCE resigns. Result: 0-1`). It offers a draw
(`SiCE offers a draw (type draw to accept)`) when the tablebases show a draw, or from move 40
when its last five scores were all within ±0.10; at most once every 20 half moves.

## Endgame training

**`new endgame <pieces>`** starts a new game from a random legal position. Name White's pieces
first, then Black's, both with the king: `KQK`, `KRK`, `KBBK`, `KBNK`, `KPK`, `KQKR`, `KRPKR`,
with 3 to 7 pieces in all (upper or lower case). You play White and move first, SiCE defends:

```
new endgame KBNK
Endgame KBNK: you play White, SiCE defends. White wins with best play.
```

- White wins every position that SiCE can look up: in the Syzygy tables (`SyzygyPath`) or else in
  the [built-in bitbases](https://github.com/silitho/SiCE/wiki/Endgame-tablebases-Syzygy#built-in-bitbases) for up to 4 pieces. The bitbases for 4 pieces without
  pawns take a few seconds the first time.
- Otherwise SiCE says `Result unknown: no table for this material.`, and the position may be a
  draw. This applies to 5 and more pieces without Syzygy. With 4 pieces and pawns (e.g. `KPKP`) the
  bitbases are computed in the background, which can take more than a minute; repeat the command
  later to get a won position.
- No side is in check, and White cannot capture, promote or give mate with the first move.
- For a material that White cannot win, such as `KNNK`, SiCE reports
  `No position found that White wins with KNNK` and the current game goes on.
- SiCE plays on to the end, even with `Can resign`. It uses the current `level` and strength; for
  the toughest defence leave `UCI_LimitStrength` off.
- `train on` works here as well: SiCE then reports a move that gives the win away, and `undo` takes
  it back. `hint` shows a good move, `hint 1` only its theme.
- With a fixed `RandomSeed` the same material always gives the same position.

## Hints in stages

`hint 1` to `hint 3` help you find the move yourself. Ask for the next stage only if you need it:

```
fen 1rbq1rk1/p1p1bppp/2p2n2/8/Q1BP4/2N5/PP3PPP/R1B2RK1 b - - 0 1
hint 1
Theme: a double attack
hint 2
Piece: rook on b8
hint 3
Hint: Rb4 (b8b4), score +3.66, depth 8
```

- All three stages speak about the same move. SiCE searches once, at the current `level`; the next
  stages answer at once. After a move, a new position or a new level SiCE searches again.
- `hint` without a number works as before: it searches every time and shows the move. The stages
  asked for afterwards belong to that move.
- Only the first theme that fits is named, for example `mate in 2`, `win material`, `threaten mate`,
  `a sacrifice`, `a double attack`, `a discovered attack`, `pin a piece`,
  `meet a threat to your material`, `a pawn break` or `develop a piece`. If nothing special is
  behind the move, SiCE says `improve your position`.
- The theme never names a square. Some themes imply the piece, such as `advance a passed pawn`.
- This fits well with `train on`: after a reported mistake type `undo`, then `hint 1`.

## Analysis and annotation

**`analyze`** searches the current position without end and prints one line per iteration:
depth, score, time, nodes and the best line in SAN, e.g.
`14  +0.34  0.2s  335560  e4 e5 Nf3 Nc6 Bc4`. The score is from the view of the side to
move, in pawns; `#3` means mate in 3, `-#2` mated in 2. While the analysis runs, a move,
`undo` or `new` (without arguments) changes the position and the analysis goes on there. `exit` (or `analyze`
again) ends it; any other command ends it as well and is then carried out.

**`annotate <pgn> <out> [time <ms>] [margin <cp>]`** (console mode, UCI mode or
`sice annotate …` on the command line) searches every main-line move of every game in the
PGN file and writes the games to `<out>`:

- after each move its evaluation from White's view with the depth, e.g. `{+0.35/14}`
  (mates without depth: `{#3}`);
- if the move was worse than SiCE's choice by at least `margin` centipawns (default 50), the
  mark `$2` (`?`), from three times the margin `$4` (`??`), and SiCE's better line (up to 8
  half-moves) as a variation with its evaluation;
- at the end of the game a summary for each side, e.g.
  `{White: avg loss 17 cp, 7 ?, 5 ?? | Black: avg loss 14 cp, 6 ?, 3 ??}`: the average loss
  per move against SiCE's choice in centipawns and the number of moves marked `?` and `??`;
- before it the same figures for each phase of the game, e.g.
  `{Phase middlegame: White: avg loss 31 cp, 5 ?, 3 ?? | Black: avg loss 12 cp, 2 ?, 1 ??}`;
- if the PGN has clock times (`%clk`, as in games from Lichess and Chess.com), the thinking times:
  `{Time: White: good moves 8.2 s, marked moves 15.3 s, longest 62.0 s (17. Nf3) | Black: …}`
  with the average for moves without and with a mark and the longest think;
- the original headers, plus `[Annotator "SiCE <version>"]` and, where they are missing, `ECO` and
  `Opening`. Original comments and variations are not copied.

The endgame begins when both sides together have at most 6 queens, rooks, bishops and knights. The
middlegame begins at 10, or earlier when a side has fewer than 4 of its own pieces left on its back
rank. The increment for the thinking times comes from the tag `TimeControl`; the first move of each
side has no time.

`time` is the search time per move in milliseconds (default 1000). Numbers outside the allowed
ranges (`time` 1–3600000, `margin` 1–10000), negative ones included, are set to the nearest
allowed value. A move that is not the
best one is searched a second time on its own, so a game of 80 half-moves takes up to about
`2 × 80 × time`. Chess960 games (`Variant "Chess960"`) are supported; games with another
variant or an invalid FEN are skipped. An illegal move ends the game there with a comment. Every
game needs at least one tag such as `[Event "?"]`; games without tags are not read.
For the average loss, evaluations count as at most ±10 pawns, mates included, so one missed
mate does not decide the whole figure. The figure depends on `time`: compare only games
annotated with the same setting.

If the file holds at least 10 games of the same player (same name in `White` or `Black`), SiCE
also estimates that player's performance from all these games together, e.g.
`info string annotate: player Miller games 12 avg loss 45 cp, performance about 1750 Elo (+-270)`:

- The scale is that of Lichess ratings in blitz and rapid games. The estimate is calibrated with
  games of human players from 800 to 2400; outside this range SiCE says `below 800 Elo` or
  `above 2400 Elo`. It is not meant for games of engines.
- It is rough: about two out of three players are within the range in brackets (±270 for 10 to 19
  games, ±230 from 20 games on). `time` hardly matters from 50 ms on; much shorter times give
  figures that are too low. A single game says far too little, so there is no figure for it.
- A line `info string annotate: phases Miller games 12 opening avg loss 21 cp, middlegame avg loss 58 cp, endgame avg loss 40 cp`
  shows in which phase the player loses most.
- Games from a set-up position, Chess960 games and games of fewer than 20 half-moves do not count,
  and there is no estimate while SiCE's playing strength is reduced.

SiCE reports `info string annotate: game <n> plies <n> marked <n>` the opening and the summaries for every game and finally
`info string annotate: wrote <out> games <n> marked <n> time <ms> ms`. An existing file is
overwritten.

```
sice annotate mygames.pgn mygames-annotated.pgn time 2000 margin 70
```

## Puzzles from your games

**`puzzles <pgn> <out> [time <ms>] [margin <cp>]`** (console mode, UCI mode or `sice puzzles …`
on the command line) looks for turning points in the games of a PGN file and writes them to
`<out>` as EPD, one position per line:

```
r1bqkb1r/pppp1ppp/2n2n2/4p2Q/2B1P3/8/PPPP1PPP/RNB1K1NR w KQkq - bm Qxf7#; dm 1; pv Qxf7#; id "Smith - Jones, 2026.12.20, move 4";
```

`bm` is the solution, `pv` the line that follows (up to 8 half-moves) and `id` names the game
and the move. `ce` is the evaluation in centipawns for the side to move; for a mate `dm` gives
the number of moves instead. A position becomes a puzzle when

- the opponent's last move lost at least `margin` centipawns (default 200), or the player missed
  the best move; the position after the last move of the game counts as well;
- the best move is at least `margin` better than every other move (evaluations count as at most
  ±10 pawns, mates included);
- the second-best move does not win anyway (below +3.00), and the best move does not leave a
  lost position (at least −1.00);
- the player missed it, or it is more than simply taking back on the square where the opponent
  just captured.

`time` is the time per search in milliseconds (default 1000). `time` and `margin` have the same
ranges as in `annotate`, and numbers outside them are set to the nearest allowed value. Every position is searched once and
the turning points a second time, so a game of 80 half-moves takes about 80 to 160 times `time`.
SiCE always searches at full strength. The same position is written only once. Chess960 games,
other variants and games without tags are treated as in `annotate`; an illegal move ends the game,
and the position before it still counts. An existing file is overwritten.
SiCE reports `info string puzzles: game <n> plies <n> found <n>` for every game and finally
`info string puzzles: wrote <out> games <n> puzzles <n> time <ms> ms`.

The file works with [`epd`](https://github.com/silitho/SiCE/wiki/EPD-test-suites), which checks how many of the puzzles an engine
setting solves:

```
sice puzzles mygames.pgn puzzles.epd time 2000
sice --option UCI_LimitStrength=true --option UCI_Elo=1500 epd puzzles.epd 1000
```
