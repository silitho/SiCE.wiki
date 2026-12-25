<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Stellungslernen)

With `PositionLearning` = true SiCE learns from its own mistakes across games, like Crafty's
position learning. After each of its own game searches (with a clock or `movetime`, at full
strength, not in analysis) it compares the score with that of its previous own search. If the
score fell by at least `PositionLearnMargin` cp (default 50), the new search found a problem
that the earlier one missed: SiCE saves that position with the search result (best move,
score, depth) in `PositionLearnFile` (default `sice-positions.lrn` in the working directory)
and reports `info string position learning: score fell from <a> to <b>, position saved (<n> learned)`.

Before every search the learned positions are loaded into the hash table. When SiCE later
reaches a position from which the learned one can be reached, the search already knows the
deeper result and avoids walking into the same line again, which helps above all against
opponents with a fixed repertoire. The file holds at most 100 000 positions, one per line
(`<key> <move> <score> <depth>`); delete it to forget everything. Mate and tablebase scores
are not learned.
