<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Geschwindigkeitstest)

`speedtest [seconds]` (UCI mode, console mode or `sice --threads 4 speedtest` on the command
line) measures how fast SiCE searches with several threads. It searches the 34 positions of
`bench` twice: first with 1 thread, then with the number of threads set in `Threads`. Each run
takes `seconds` seconds (1 to 3600, default 10), shared equally by the positions.

```
Speedtest: 34 positions, 10 s per run, Hash 256 MB
Threads 1: Nodes 11170847  Time 9525  NPS 1172792
Threads 4: Nodes 45143406  Time 9532  NPS 4735984
Speedup: 4.04
NPS: 4735984
```

`Speedup` is the `NPS` of the second run divided by that of the first. The last line is the
`NPS` with all threads.

- With `Threads` = 1 there is only one run and a note instead of `Speedup`.
- The hash table has 256 MB, or your `Hash` setting if that is larger. Both runs start with an
  empty table. Your setting is restored afterwards; the contents of the table are lost.
- SiCE always searches at full strength, without book, tablebases and bitbases.
- Run it on an otherwise idle computer. The numbers differ by several percent from run to run,
  so `Speedup` can come out slightly above the number of threads. Unlike `bench`, the node
  counts are not reproducible.
