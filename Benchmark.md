<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Benchmark-DE)

`bench [depth]` (UCI mode, console mode or `sice bench [depth]` on the command line) searches
34 fixed positions to a fixed depth (default 13) with `Threads` = 1 and `Hash` = 16 MB, without
book and tablebases. The transposition table and the history are cleared before every position,
so the node count is the same on every run, platform and `SICE_ARCH` build.
The Linux and Windows downloads hold two engines, for processors with and without AVX2, and pick
one at start. `sice --cpu` shows which one runs (`x86-64-avx2` or `generic`). To compare their
speed, set the environment variable `SICE_CPU=generic`, for example `SICE_CPU=generic sice bench`
on Linux. A program built without `tools/universal-build.sh` does not know `--cpu`.

The macOS download is one universal program for Apple Silicon and Intel Macs. The download for Linux
on ARM64 (for example Raspberry Pi 4 and 5 with a 64-bit system) is statically linked. Neither
knows `--cpu`.
Your `Hash` setting is restored afterwards. The number is the depth, not the thread count:
`bench 4` searches to depth 4. To measure the speed with several threads, use
[`speedtest`](https://github.com/silitho/SiCE/wiki/Speed-test).
If `Threads` is set above 1, `bench` prints a line `Note: bench always searches with 1 thread …`
before the positions as a reminder; the `Nodes:` and `NPS:` lines are unchanged.

```
Position 1/34: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1  bestmove e2e4
...
Nodes: 4118123
NPS: 1580000
Time: 2606
```

`Nodes` is a fingerprint of the search: every change to search or evaluation changes it.
`bench` is also the training run of the profile-guided build (`tools/pgo-build.sh`, see README).
