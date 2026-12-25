<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Eröffnungsbuch)

SiCE reads Polyglot books (`.bin`). With `OwnBook` = true it asks `GuideBookFile` first and
then `MainBookFile` (alias `BookFile`) before every search; on a hit it answers `bestmove`
at once, without a search. Not used for `go infinite`, `go ponder`, `go mate`, `go searchmoves` and in Chess960 mode.

- **Choice:** random, weighted by the book weights. `BookFilter` drops moves whose weight is
  below that percentage of the total weight; `BookBestMove` = true always plays the heaviest
  move. The same `RandomSeed` gives the same choice.
- **Book depth:** with a limited strength (or an `NpsLimit` from 1 to 100000) the book is only used up to
  the book depth, NpsLimit · 256 / 100000 plies (see the calibration table above). `BookDepth` (plies, 0 = no limit) limits it in
  any case; the smaller limit wins.
- **Book learning:** with `BookLearning` = true SiCE remembers the book moves it played in a
  game. The average score of its first 6 searches after the book (at least 2, if the game ends
  earlier) rates these moves and is stored in `BookLearnFile` (default `sice.lrn` in the working
  directory). In later games the weight of a rated move is multiplied by (100 + average) / 100,
  between 10 % and 300 %: openings that went well are played more often, bad ones less often.
  Delete the file to forget everything.
- **Rodent options:** `UseBook` = false switches the book off as well (profiles may set it);
  `VerboseBook` = true prints all book moves of the position with weight and share as
  `info string book main: e2e4 120 (60%) d2d4 80 (40%)`. `UCI_AnalyseMode` also switches the
  book off.
- **Search path:** the name as given (absolute or relative to the working directory), then
  `books/<name>` and `<name>` next to the SiCE program.
- **Missing file:** `info string error: book not found: <name>`; SiCE plays without that book.
  Book paths from personality profiles that do not exist are skipped silently.
- **Empty or damaged file:** `info string error: book is empty: <name>` or
  `info string error: book is damaged: <name>`; SiCE plays without that book. A book counts as
  damaged if its size is not a multiple of 16 bytes or its entries are not sorted by key, for
  example after an interrupted download or if the file is not a Polyglot book.

## Checking the book in console mode

`book` lists the moves of the current position, first from `GuideBookFile`, then from
`MainBookFile`, heaviest first. It also works while `OwnBook` is off:

```
setoption name MainBookFile value mybook.bin
book
Main book: mybook.bin
  e4      e2e4   weight   120   60%
  d4      d2d4   weight    80   40%
SiCE does not use the book here: OwnBook is off
```

- The weights are those of the file, before `BookFilter` and `BookLearning`. So a move in the list
  can be one that SiCE never plays, for example with a share below `BookFilter`.
- SiCE plays from the guide book first; the main book only counts if the guide book has no usable move.
- The last line appears only if SiCE would not ask the book in this position, and names the reason
  (`OwnBook`, `UseBook`, `UCI_AnalyseMode`, Chess960, `BookDepth` or the limited strength).
- `no moves for this position`: the position is not in that book. Without any book:
  `No book open. Set one with: …`.

## Building a book from PGN

`makebook <pgn> <bin> [plies <n>] [min <n>] [side white|black|both] [player <name>]` (UCI mode, console mode
or `sice makebook …` on the command line) builds a Polyglot book from the main lines of the
games in a PGN file, for example your own personality book:

```
sice makebook games.pgn books/mybook.bin plies 24 min 5 side white
```

- `plies` (default 30): how many half-moves of each game go into the book.
- `min` (default 3): a move needs at least this many games to be kept.
- `side` (default `both`): only White's or only Black's moves, e.g. for a repertoire book.
- `player` (default all players): only the moves of this player, with the name written as
  explained in [Style of a player](https://github.com/silitho/SiCE/wiki/Personality-profiles#style-of-a-player). The book then contains what the player
  scored with, so SiCE can play the openings of your next opponent against you:
  `sice makebook games.pgn books/opponent.bin min 1 player Carlsen, Magnus`. Together with `side`
  it covers only the games with that colour. Games without the player count as skipped.
- **Weights:** every game gives the move that was played 2 points for a win and 1 for a draw
  of the side that played it, nothing for a loss. Moves that never scored are left out. If a
  weight is larger than 65535, all weights are scaled down in proportion.
- Games without a result (`*`), Chess960 games and games with a Chess960 start position are
  skipped. An illegal or unreadable move ends the game at that point; the moves before it count.
- SiCE reports `info string makebook: games … used … skipped … bad moves … positions …` and
  `info string makebook: wrote <bin> entries … positions … time … ms`, or
  `info string error: makebook: …`. An existing file is overwritten.
