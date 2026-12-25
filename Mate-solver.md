<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Mattlöser)

`go mate <n>` asks: can the side to move force mate in at most n moves? A proof-number search
answers it. It is made for chess problems and proves its answer against every defence:

```
position fen kbK5/pp6/1P6/8/8/8/8/R7 w - - 0 1
go mate 2
info depth 3 seldepth 3 multipv 1 score mate 2 nodes 128 … pv a1a6 b7a6 b6b7
bestmove a1a6 ponder b7a6
```

- The limit grows move by move, so SiCE normally finds the shortest mate. If that takes long, it
  also tries the full n; a mate found that way may not be the shortest, and SiCE says so:
  `info string a shorter mate is not excluded, no mate in 3`.
- `info string no mate in <n>` means it is proven that there is no mate in n moves or fewer. SiCE then
  ends the search with the move of a normal search to depth 8, which runs first.
- Quiet positions with many pieces take long from about n = 5 on. `movetime`, `nodes`, the clock or
  `stop` end the search; then `info string mate search stopped, no mate in <k>` tells how far the
  proof got. `depth <d>` limits the mate to d half moves.
- With `MultiPV` above 1 SiCE looks for further first moves that also mate in at most n (second
  solutions, "cooks"). To check only certain first moves, add `searchmoves`.
- The search runs on one thread (`Threads` has no effect) and ignores the opening book, Syzygy at
  the root, `Use MCTS` and all strength limits. The 50-move rule and positions that already
  occurred twice in the game count as draws.
- Its table takes up to the size of `Hash` in addition, at least 64 MB, only while it runs.
