<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Endspiel-Tablebases-Syzygy)

`setoption name SyzygyPath value <folders>` loads Syzygy tables (`.rtbw` WDL and `.rtbz` DTZ,
up to 7 pieces) via Fathom. Several folders are separated by `:` (macOS, Linux) or `;`
(Windows). SiCE answers `info string syzygy: <n> tables, max <k> pieces`, or
`info string error: no Syzygy tables found in <folders>` (tablebases off).
`<empty>` switches the tablebases off.

- **In the search** the WDL tables replace the evaluation of positions with at most k pieces,
  right after a capture or pawn move and without castling rights.
- **At the root** the DTZ tables keep only the moves that preserve the best result under the
  50-move rule; the search then chooses among them. A won root position is shown as
  `score cp 19999` (lost: `-19999`) unless the search finds a mate.
- `tbhits` counts the tablebase probes, including the built-in bitbases.
- **Controlling the probes** (useful on slow drives): `SyzygyProbeLimit` caps the number of
  pieces (e.g. 5 to use only the 5-piece tables of a 6-piece set). `SyzygyProbeDepth` lets the
  search probe positions with as many pieces as the largest usable table only at that remaining
  depth or more; smaller endgames are always probed. For tables on a hard disk set
  `SyzygyProbeDepth` to 8: this is what Komodo calls "Smart Syzygy". The many probes at low depth
  then go only to the smaller tables, which are small enough to stay in memory, and the large
  tables are read much less often. 100 keeps them out of the search almost completely. On an SSD
  keep the default 1. The root is always probed. `Syzygy50MoveRule` off treats wins that
  need more than 50 moves (cursed wins) as wins, for games without the 50-move rule.
- **Swindle mode** (`Swindle` = true): if the root position is a tablebase draw, SiCE still
  plays only moves that keep the draw, but chooses among them by a normal search without
  tablebases and bitbases below the root, so it keeps the position that is hardest for the
  opponent instead of the first drawing move. In a lost position it plays only the moves with the
  longest way to the loss (largest DTZ) and chooses among them the same way. The reported score
  stays the tablebase result. Not active with `go infinite` or `UCI_AnalyseMode`.

## Built-in bitbases

Without Syzygy files SiCE still knows the result of every position with up to 4 pieces
(kings included), for example KPK, KRKP, KQKR or KPKP. Option `Bitbases` (default on):

- The tables are not shipped as files. When a game reaches at most 6 pieces, SiCE computes
  the tables that captures and promotions can reach, in a background thread (about 0.1 s for
  3 pieces, a few seconds to about a minute for 4 pieces with pawns, 2 to 4 MB each). The
  search uses each table as soon as it is ready; the first moves of such an endgame can
  therefore differ between runs. `Bitbases` off makes the search fully reproducible.
- **In the search** a known draw ends the line with the draw score. A known win or loss adds
  ±1000 cp to the evaluation, so the evaluation still leads to the mate or conversion.
- Syzygy tables take precedence where they answer. The bitbases ignore the 50-move rule
  (no 4-piece win needs more than 50 moves) and positions with castling rights or an en
  passant square. `bench` does not use them.
