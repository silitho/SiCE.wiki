<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Suchausgabe)

After each completed iteration SiCE prints
`info depth … seldepth … multipv … score cp|mate … nodes … nps … hashfull … tbhits … time … pv …`.
`score cp` is in centipawns from the side to move, `score mate n` counts moves (negative:
SiCE gets mated). Scores outside an aspiration window carry `lowerbound` or `upperbound`. With `MultiPV` above 1 these intermediate lines are left out, so every depth shows exactly one line per `multipv` number.
With `UCI_ShowWDL` on, `wdl <w> <d> <l>` follows the score: the expected win, draw and loss
rates in per mille from the side to move, estimated from the score and the game move number
(a mate score gives `1000 0 0` or `0 0 1000`). The estimate comes from SiCE's own win-rate
model, fitted on about 2 600 self-play games (depth 9): early in the game a lead of about
0.85 pawns wins half of the games, at move 40 about 1.3 pawns, because longer games are drawn
more often.
With `NormalizeEval` on, `score cp` (and the score in XBoard and console thinking output) is
divided by that 50 % value, so +1.00 always means a 50 % chance to win, whatever the move
number, and scores of different versions and profiles become comparable. Mate and
tablebase scores stay as they are; `wdl` still uses the raw score.
After one second `info currmove … currmovenumber …` is shown. Without a legal move SiCE
answers `info depth 0 score mate 0` (checkmate) or `info depth 0 score cp 0` (stalemate)
and `bestmove 0000`.

**`Detect Fortress`** (default false) gives a hint in analysis (`go infinite`, `UCI_AnalyseMode`
or the console command `analyze`) when an advantage of at least one pawn does not grow any more:

    info string possible fortress: score almost unchanged from depth 9 to 20, the advantage may not be winnable

In a won position the score normally rises with the depth; in a fortress it stands still. SiCE
reports it from depth 20 on, when the last 12 depths differ by at most 10 centipawns. It also
reports it when the last 10 depths differ by at most 5 % of the score and the stronger side has
pawns, but captures or moves a pawn at most once in each of these main lines. If the score moves by
more than 20 centipawns and more than 10 % later, SiCE takes the hint back
(`possible fortress withdrawn: score changed at depth …`). It is only a hint: a win that needs a
very long plan can look like a fortress, and a fortress with a moving score is missed. If the
position is already in the hash table from an earlier analysis, only depths beyond that one
count, so the hint comes later. There is no hint when the tablebases or bitbases know the
result, with `Use MCTS`, or in XBoard mode.

**`Avoid Repetitions`** (default false) makes the lines in won positions easier to read. It works
only in analysis (`go infinite`, `UCI_AnalyseMode`, the console command `analyze` and XBoard's
`analyze`). SiCE counts a position repeated within a line as a draw anyway, but the winning side can still move
to and fro while the opponent makes waiting moves. With this option, as soon as one side is at
least 1.5 pawns ahead, a move that brings all pieces of that side back to an earlier setup of the
line counts as a draw as well, so SiCE looks for a line that makes progress. Captures and pawn
moves start the count anew, and moves out of check are exempt.

The restriction can hide a win that needs such a manoeuvre, above all triangulation in pawn
endings (the king loses a move by walking in a triangle). If the lead drops below 0.75 pawns, SiCE
gives the restriction up for the rest of the search. That does not catch every case: the score can
stay high while SiCE misses the best move, or a slower win is shown. In pawn endings leave the
option off, and check a surprising result without it. The scores also differ a little, and the
analysis does not share hash entries with searches without the option while the restriction is
active. There is no effect with `Use MCTS`.

**`Minimal Reporting`** (default 0) reduces the output for slow GUIs and tournament servers:
`info` lines (including `currmove`) for depths below the value are not printed. Before
`bestmove` SiCE always prints at least one line, the last completed one, so that the final
`pv` starts with the bestmove. Example: with 10, `go depth 12` prints only depths 10 to 12.
