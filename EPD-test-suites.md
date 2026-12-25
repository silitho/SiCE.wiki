<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/EPD-Testsuiten)

`epd <file> [ms]` (UCI mode, console mode or `sice epd <file> [ms]` on the command line) reads
EPD positions with the operations `bm` (best move) and/or `am` (move to avoid), searches each
for `ms` milliseconds (default 1000) and counts a position as solved when the bestmove is one of
the `bm` moves and none of the `am` moves. Moves are given in SAN (`Qg6`, `Rxb2`, `O-O`, `+`,
`#`, `!`, `?` are ignored) or UCI notation; `id "…"` names the position. Lines starting with
`#` are skipped; lines with an invalid position, an illegal move or neither `bm` nor `am` are
reported as `info string error: epd line <n>: …` and skipped.

The search uses the current settings (`Threads`, `Hash`, profile, strength options) with
`MultiPV` 1 and clears the hash table and the history before each position. No book is used.

```
sice epd tests/data/wac.epd 100
1/300 WAC.001: bm Qg6  played Qg6  ok
...
300/300 WAC.300: bm g6  played g6  ok
Solved: 266/300 (88.7 %)
Nodes: 57621444
Time: 27883
```

`epd` also shows whether `Tactical Mode` or `Tactical Threads` help on your positions, for example
`sice --threads 4 --option "Tactical Threads=1" epd <file> 1000`. In our test they did not: with
4 threads and 0.25 seconds per position on 605 hard Lichess puzzles, the normal search solved
76 %, one tactical thread 73 %, three 69 % and `Tactical Mode` 68 %; with 1 second on an Apple M4
94, 94, 92 and 90 %. Some puzzles were solved only
with less pruning, so they can still be worth a try when an analysis seems to miss something.
