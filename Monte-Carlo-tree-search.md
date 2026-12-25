<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Monte-Carlo-Baumsuche)

`setoption name Use MCTS value true` replaces the alpha-beta search by a Monte Carlo tree search
(UCT). It plays differently and gives cheap additional lines with `MultiPV`, but it is clearly
weaker than the normal search; use it for analysis or variety, not for maximum strength.

- Only the main thread searches; `Threads` has no effect in this mode.
- Every new position in the tree is valued by a quiescence search. Mates found in the tree are
  proven and shown as `score mate`. The move played is the one visited most often.
- `MCTS Explore` sets how wide the tree grows (default 4 = 0.04, best in games). Low values may
  miss sacrifices; for tactical analysis try 25 to 50. `MCTS Hash` is the tree memory;
  when it is full, the search continues without growing the tree.
- `go depth N` ends when the main line is N half moves long. `info depth` is the length of the
  main line, `seldepth` the deepest point of the tree. Output comes about once per second.
