<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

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
