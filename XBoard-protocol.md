<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/XBoard-Protokoll)

For WinBoard, XBoard and other GUIs without UCI, SiCE speaks the XBoard/CECP protocol
(version 2). It starts when the first input is `xboard`. Search, options and strength are the
same as in UCI mode.

- `protover 2` is answered with the features (`ping`, `setboard`, `usermove`, `time`, `draw`,
  `analyze`, `memory`, `smp`, `egt="syzygy"`, variants `normal` and `fischerandom`) and one
  `feature option=…` per UCI option, so the GUI can show the engine settings.
  Not listed are `Hash`, `Threads` and `SyzygyPath` (set with `memory`, `cores` and `egtpath`),
  `Ponder`, `UCI_Chess960` and `UCI_EngineAbout`.
- Supported commands: `new`, `variant`, `force`, `go`, `playother`, `usermove` (and plain
  moves), `?` (move now), `level`, `st`, `sd`, `time`, `otim`, `post`, `nopost`, `setboard`,
  `undo`, `remove`, `analyze`, `exit`, `ping`, `result`, `memory` (sets `Hash`), `cores`
  (`Threads`), `egtpath syzygy <path>` (`SyzygyPath`), `option <name>=<value>` (check options: `1` or `0`), `quit`.
  `computer`, `name`, `rating`, `random` are accepted and ignored.
- `hard` switches pondering on, `easy` off. While the opponent thinks, SiCE searches the
  expected reply; if it comes, the search simply continues (ponder hit), otherwise it stops
  and SiCE searches the new position.
- `draw` (draw offer): SiCE answers `offer draw` to accept if its last score is not better than
  a draw for it (−`Contempt`). It offers a draw itself (`offer draw`) under the same rules as
  in console mode, and with `Can resign` it sends `resign` in lost games.
- `hint` answers `Hint: <move>` (the expected reply, or a book move). If there is neither, for
  example before SiCE's first search and without a book, it prints nothing.
- `bk` lists the book moves of the position with their share in percent.
- SiCE answers its moves with `move <move>` (coordinates; Chess960 castling as `O-O`/`O-O-O`)
  and announces a finished game, e.g. `1-0 {White mates}`. That is also its answer to `go` in a
  finished game, and to a move of the opponent that ends the game (not in `force` mode). Illegal input moves are answered
  with `Illegal move: <move>`, unknown commands with `Error (unknown command): <command>`.
- With `post`, each iteration prints `<depth> <score> <time in centiseconds> <nodes> <pv>`,
  the score in centipawns, mates as 100000 + moves (negative when SiCE is mated), the PV in SAN.
