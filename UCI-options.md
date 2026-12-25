<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/UCI-Optionen)

Option names are case-insensitive. Spin values outside the range, however large, are clamped to the
nearest valid value (with an `info string warning`). `<empty>` means an empty string.

| Option | Type | Default | Range | Effect |
| :-- | :-- | :-- | :-- | :-- |
| `Hash` | spin | 64 | 1–65536 MB | Size of the transposition table. |
| `Threads` | spin | 1 | 1–256 | Number of search threads (Lazy SMP). |
| `NumaPolicy` | combo | `auto` | auto, none | `auto` binds the search threads to the NUMA nodes of large multi-processor machines (only with more than one node); `none` leaves it to the system (see *Large machines*). |
| `Large Pages` | check | true | – | Hash table in large pages where the system offers them (see *Large machines*). |
| `Clear Hash` | button | – | – | Clears the transposition table. |
| `Hash File` | string | `sice.hash` | path | File for `Save Hash to File` and `Load Hash from File`. |
| `Save Hash to File` | button | – | – | Writes the whole hash table to `Hash File` (not during a search). |
| `Load Hash from File` | button | – | – | Reads the hash table from `Hash File`; the table takes the size stored in the file. |
| `Never Clear Hash` | check | false | – | `ucinewgame` keeps the hash table (for long analyses). |
| `MultiPV` | spin | 1 | 1–256 | Number of principal variations shown. |
| `MultiPV_cp` | spin | 0 | 0–10000 | With `MultiPV` > 1: lines more than this many centipawns worse than the best line are not shown. 0 = show all. |
| `FiftyMoveDistance` | spin | 50 | 5–50 | For analysis: the search treats a position as drawn after this many moves without capture or pawn move (50 = the normal rule). Shows early which advantages cannot be converted. |
| `White Contempt` | check | false | – | `Contempt` counts from White's point of view instead of SiCE's side, so the evaluation does not jump between the moves of an analysis. It then also applies with `UCI_AnalyseMode`. |
| `Detect Fortress` | check | false | – | For analysis: reports when an advantage can probably not be won because the defender has a fortress (see *Search output*). Search and evaluation stay the same. |
| `Avoid Repetitions` | check | false | – | For analysis: in a won position the winning side does not move its pieces to and fro in the lines (see *Search output*). Can miss triangulation, so do not use it for pawn endings. |
| `Ponder` | check | false | – | Tells the GUI that SiCE can ponder. |
| `Can resign` | check | false | – | In console and XBoard mode SiCE resigns when its last three searches all scored at or below −`Resign threshold`. In UCI mode the GUI decides. |
| `Resign threshold` | spin | 700 | 100–10000 cp | Score for `Can resign`. |
| `Move Overhead` | spin | 50 | 0–5000 ms | Safety margin per move for GUI and network delays. |
| `Minimum Thinking Time` | spin | 20 | 0–5000 ms | With a clock (`wtime`/`btime`) SiCE plans at least this long per move, if the remaining time allows. A single legal move is still played at once. |
| `nodestime` | spin | 0 | 0–10000 | Nodes per millisecond. If > 0, the time management with a clock counts searched nodes instead of real time (nodes / `nodestime` = milliseconds), so test runs are reproducible regardless of machine load. 0 = real time. |
| `UCI_Chess960` | check | false | – | Chess960 mode (X-FEN and Shredder-FEN, castling as "king takes rook"). |
| `UCI_LimitStrength` | check | false | – | Limit the playing strength to `UCI_Elo`. |
| `UCI_Elo` | spin | 2800 | 800–2800 | Target Elo when the strength is limited. |
| `HumanErrors` | check | false | – | With limited strength: human-like errors by `UCI_Elo` (knowledge loss and an error window for the move choice, more errors in time trouble, see *Playing strength and style*). |
| `MoveError` | spin | 0 | 0–1000 | Error window in cp for the move choice; 0 = by `HumanErrors` (or off). |
| `BlunderError` | spin | 0 | 0–2000 | Larger error window in cp, used with probability `BlunderPercent`; 0 = by `HumanErrors` (or off). |
| `BlunderPercent` | spin | 0 | 0–100 | Probability in % of using `BlunderError` instead of `MoveError`; 0 = by `HumanErrors` (or off). |
| `SimulateThinkingTime` | check | true | – | With limited strength and a clock, SiCE plays easy moves quickly and takes longer for difficult ones (see *Playing strength and style*). |
| `Adaptive Strength` | check | false | – | With limited strength, `UCI_Elo` adapts during the game: weaker when SiCE is clearly better, stronger when it is clearly worse (see *Playing strength and style*). |
| `Adapt Between Games` | check | false | – | With limited strength, SiCE plays 50 Elo weaker after a game it won and 50 Elo stronger after one it lost (see *Playing strength and style*). |
| `StrengthFile` | string | `sice-strength.lrn` | path | File with the strength reached by `Adapt Between Games` (created when needed). |
| `OwnBook` | check | false | – | Use the opening book. |
| `MainBookFile` | string | `<empty>` | path | Main book (Polyglot). `BookFile` is an alias. |
| `GuideBookFile` | string | `<empty>` | path | Guide book (Polyglot), asked before the main book. |
| `BookFilter` | spin | 20 | 0–100 % | Drops book moves below this share of the total weight. |
| `BookBestMove` | check | false | – | Always play the book move with the highest weight. |
| `UseBook` | check | true | – | Rodent option: false switches the book off even with `OwnBook` (a profile may set it). |
| `VerboseBook` | check | false | – | Prints all book moves of the position with weight and share (`info string book …`). |
| `BookDepth` | spin | 0 | 0–500 | Use the book only up to this many plies of the game (0 = no limit). |
| `BookLearning` | check | false | – | Book learning: later games prefer book moves that led to good positions (see *Opening book*). |
| `BookLearnFile` | string | `sice.lrn` | path | File with the learned book data (created when needed). |
| `PositionLearning` | check | false | – | Position learning: remembers positions where its score fell and avoids them later (see *Position learning*). |
| `PositionLearnFile` | string | `sice-positions.lrn` | path | File with the learned positions (created when needed). |
| `PositionLearnMargin` | spin | 50 | 10–1000 cp | Score drop between two own moves from which a position is learned. |
| `SyzygyPath` | string | `<empty>` | path(s) | Syzygy folders, separated by `:` (macOS/Linux) or `;` (Windows). |
| `SyzygyProbeDepth` | spin | 1 | 1–100 | Minimum remaining depth for probes in the search with as many pieces as the largest usable table; smaller endgames are always probed. 8 is a good value for slow drives. |
| `SyzygyProbeLimit` | spin | 7 | 0–7 | Largest number of pieces that is probed; 0 switches the tablebases off without unloading them. |
| `Syzygy50MoveRule` | check | true | | Respect the 50-move rule; off: cursed wins and blessed losses count as wins and losses. |
| `Swindle` | check | false | | In a tablebase draw or loss, pick among the moves that hold the result (or resist longest) the one with the most practical chances. Games only, not in analysis. See [Endgame tablebases](https://github.com/silitho/SiCE/wiki/Endgame-tablebases-Syzygy). |
| `Bitbases` | check | true | – | Built-in win/draw/loss tables for up to 4 pieces, computed in memory (see *Endgame tablebases*). |
| `PersonalityFile` | string | `<empty>` | path | Loads a Rodent IV personality profile. |
| `OnlineBook` | check | false | – | Only in builds with `SICE_ONLINE`: ask the chessdb.cn opening database when the local book has no move (see *Online services*). |
| `OnlineBookLimit` | spin | 20 | 0–500 | Only with `SICE_ONLINE`: ask the online book up to this move number (0 = no limit). |
| `OnlineSyzygy` | check | false | – | Only with `SICE_ONLINE`: ask the Lichess tablebase for positions with up to 7 pieces that the local tables do not cover. |
| `Personality` | combo | `<none>` | profiles | Drop-down list of the profiles in `profiles/` next to the program (file names without `.txt`); the chosen one is loaded like `PersonalityFile`. `<none>` changes nothing. |
| `NpsLimit` | spin | 0 | 0–5000000 | Limits the nodes per second (0 = off). |
| `EvalBlur` | spin | 0 | 0–5000000 | Random noise added to the evaluation (0 = off). |
| `SearchSkill` | spin | 10 | 0–10 | Search quality (10 = full). |
| `Selectivity` | spin | 175 | 10–500 | Strength of the search reductions (Rodent default 175). |
| `SlowMover` | spin | 100 | 10–500 % | Scales the thinking time. |
| `Contempt` | spin | 0 | −500–500 cp | Value of a draw from SiCE's point of view is −Contempt. |
| `Dynamism` | spin | 100 | 0–200 % | Weight of the dynamic part of the evaluation (piece activity, king safety, threats). Higher = more active, lower = more static play; see *Evaluation parameters*. |
| `UCI_AnalyseMode` | check | false | – | Set by the GUI during analysis: no opening book (local or online) and no contempt (`Contempt`, `UCI_Opponent`, `UCI_RatingAdv` are ignored). |
| `PrintPv` | check | true | – | Rodent option: false suppresses the `info depth … pv` and `currmove` lines (only `bestmove` is sent). |
| `Taunting` | check | false | – | After each search a short comment on the game as `info string` (see *Playing strength and style*). |
| `Language` | combo | `English` | English, German | Language of `explain`, `why` and `hint`, see [Explanations in German](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names#explanations-in-german). |
| `CastleNotation` | combo | `move` | move, O-O, take | How castling is sent in standard chess: `e1g1` (move), `O-O`/`O-O-O`, or king takes rook (`e1h1`, take). Input accepts all three. Chess960 always uses king takes rook. |
| `UCI_ShowWDL` | check | false | – | Adds `wdl <win> <draw> <loss>` (per mille) to the `info` lines (see *Search output*). |
| `NormalizeEval` | check | false | – | Calibrated scores: the shown `score cp` is scaled so that +1.00 means a 50 % chance to win at this point of the game (see *Search output*). The search itself is unchanged. |
| `Armageddon` | combo | `Off` | Off, White Must Win, Black Must Win | A draw counts as a loss for the side that must win (Armageddon tie-breaks). |
| `Skill Level` | spin | 20 | 0–20 | Weaker play by choosing among several lines (20 = full strength; see *Playing strength and style*). |
| `Variety` | spin | 0 | 0–100 cp | Chooses randomly among nearly equal moves at full strength (0 = off). |
| `UCI_Opponent` | string | `<empty>` | text | Sent by the GUI: `<title> <Elo or none> <computer or human> <name>`. With an Elo, SiCE adjusts its contempt (see *Playing strength and style*). |
| `UCI_RatingAdv` | spin | 0 | −10000–10000 | Elo advantage of SiCE over the opponent; once set, it is used instead of the Elo in `UCI_Opponent`. |
| `UCI_EngineAbout` | string | version, author, license, project page | – | Information about SiCE that a GUI can show. Read-only: setting it has no effect. |
| `RandomSeed` | spin | 0 | 0–2147483647 | 0 = new random seed per game; otherwise fixed seed for all random decisions (reproducible tests). |
| `Debug Log File` | string | `<empty>` | path | Logs all input (`>>`) and output (`<<`) with time stamps. |
| `Minimal Reporting` | spin | 0 | 0–100 | No `info` lines for search depths below this value (0 = all lines); see *Search output*. |
| `Tactical Mode` | check | false | – | Analysis mode with less pruning, for combinations that the normal search misses: no razoring, reverse futility, futility or late move pruning, milder late move reductions, longer extensions. Plays weaker in games. |
| `Tactical Threads` | spin | 0 | 0–255 | Only this many of the threads search as in `Tactical Mode`, the others search normally. Needs `Threads` above 1: the main thread always searches normally, so at most `Threads` − 1 have an effect. No effect with `Tactical Mode`, which already covers all threads. In tests the normal search solved more puzzles, see [EPD test suites](https://github.com/silitho/SiCE/wiki/EPD-test-suites). |
| `Use LMR` | check | true | – | Late move reductions on/off. |
| `Null Move Pruning` | check | true | – | Null move pruning on/off (off helps in zugzwang-heavy endgame analysis). |
| `Reduction` | spin | 100 | 0–200 | Strength of the late move reductions in percent (0 = none, 200 = double). |
| `Use MCTS` | check | false | – | Search with Monte Carlo tree search instead of alpha-beta (see *Monte Carlo tree search*). |
| `MCTS Explore` | spin | 4 | 0–1000 | Exploration of the tree search in hundredths (higher = wider, lower = deeper). |
| `MCTS Hash` | spin | 64 | 1–4096 MB | Memory for the search tree. |

Changes to `Hash` and `Threads` during a search take effect with the next search.
