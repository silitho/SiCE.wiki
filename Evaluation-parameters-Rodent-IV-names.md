<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV)

Besides the options above, `uci` lists the evaluation parameters of Rodent IV under their
original names. The defaults are Rodent's values after Texel tuning on SiCE self-play games (version 0.3.23) and a fit to Stockfish scores (version 0.3.68). They can be set with `setoption` and by personality profiles. Names are case-insensitive.

| Group | Options |
| :-- | :-- |
| Piece values | `PawnValueMg`, `PawnValueEg`, `KnightValueMg`, `KnightValueEg`, `BishopValueMg`, `BishopValueEg`, `RookValueMg`, `RookValueEg`, `QueenValueMg`, `QueenValueEg` (defaults 71/120, 501/383, 503/410, 456/705, 1058/1130) |
| Material adjustments | `BishopPairMg`, `BishopPairEg`, `KnightPair`, `RookPair`, `MinorVsQueen`, `ExchangeImbalance`, `KnightLikesClosed`, `RookLikesOpen`, `Material` (weight in %) |
| Keeping pieces (own side only) | `KeepPawn`, `KeepKnight`, `KeepBishop`, `KeepRook`, `KeepQueen` |
| Piece-square tables | `PrimaryPstStyle`, `SecondaryPstStyle` (0–4), `PrimaryPstWeight`, `SecondaryPstWeight` |
| King safety and mobility | `OwnAttack`, `OppAttack`, `OwnMobility`, `OppMobility`, `FlatMobility`, `KingTropism`, `PawnShield`, `PawnStorm`, `PawnChains` |
| Pawns | `DoubledPawnMg`, `DoubledPawnEg`, `IsolatedPawnMg`, `IsolatedPawnEg`, `IsolatedOnOpenMg`, `BackwardPawnMg`, `BackwardPawnEg`, `BackwardOnOpenMg`, `PawnMass`, `PassedPawns` |
| Threats and space | `PiecePressure` (hanging and attacked pieces, only the part taken from Rodent), `Space` (central squares, default 0) |
| Pieces and patterns | `Lines` (rooks on open files and the 7th rank), `Outposts`, `FianchBase`, `FianchKing`, `ReturningB`, `blockedcpawn` |
| Stored, no effect | `PawnStructure` (unused in Rodent IV as well) |

`Dynamism` is a single control for the style, modelled on Komodo and not a Rodent parameter. It
scales four terms of the evaluation together: mobility, king safety, threats and space. Material,
piece-square tables, pawn structure, passed pawns and endgame knowledge keep their weight. 100
leaves the evaluation unchanged, 200 doubles these terms and 0 switches them off. It works on top
of the weights in the table, so it can also make a personality profile sharper or calmer; set it
after loading the profile, because loading a profile resets it to 100 unless the profile contains
its own `Dynamism` line. `eval` shows the scaled values. The default is tuned; other values are
meant for style, not for strength.

"Own" and "Opp" refer to the side SiCE plays (the side to move when the search starts; for
`eval`, the side to move). The short forms `PawnValue`, `KnightValue`, `BishopValue`,
`RookValue` and `QueenValue` set the Mg and the Eg value at once; they are accepted but not
listed. The internal Rodent names (for example `N_ATT1`, `PMG5`, `P_SH_2`) are accepted as
well, for tuning.

## The `eval` command

`eval` prints one line per term with the middlegame value (Mg), the endgame value (Eg) and
the value blended by game phase, then the total, the phase (24 = all pieces on the board,
0 = pawn endgame), the piece values in use and the score from White's point of view and
from the side to move's point of view. All term values are from White's point of view.
With `EvalBlur` (or a limited strength) an extra line `EvalBlur offset: <n>` shows the noise
included in the two scores. In drawish endgames (opposite-coloured bishops, rook endgames
without pawns, wrong bishop and similar) the sum of the terms is scaled down; a line
`Draw scale: <n>/64` before the total shows the factor. The line `Complexity` corrects the
endgame value by how winnable the position is: many pawns, passed pawns, pawns on both wings,
advanced or distant kings add to the winning side's endgame value; a pawnless or blocked
position reduces it. The correction never changes the sign of the endgame value.

In rook endgames (only kings, pawns and one or two rooks on each side) the line `Passed pawns`
also scores how close both kings are to the promotion square of a passed pawn, whether the passed
pawn has a pawn on an adjacent file, that rook pawns are worth less, and enemy pawns attacked by the king.

```
Term                        Mg      Eg   Blended
Material                     0       0         0
Piece-square tables          0       0         0
Mobility                     0       0         0
King safety                  0       0         0
Pawn structure               0       0         0
Passed pawns                 0       0         0
Tempo                       14       7        14
Threats                      0       0         0
Space                        0       0         0
Pieces                       0       0         0
Mating help                  0       0         0
Complexity                   0       6         0
Total                                         14
Phase: 24/24 (24 = opening, 0 = endgame)
Piece values Mg/Eg: P 71/120  N 501/383  B 503/410  R 456/705  Q 1058/1130  (Material 100%)
Eval (White): 14
Eval (side to move): 14
```

## The `explain` command

`explain` puts the same evaluation into words. It says who is better, then which terms make the
difference, the heaviest first, and finally the worst piece of each side:

```
fen r2qr1k1/pp1n1pp1/2p2n1p/3pN3/1b1P4/2NBP3/PPQ2PPP/R4RK1 w - - 0 13
explain
White is clearly better (+1.72 without a search).
A short search sees it differently: White is slightly better (+0.37).
Black's king on g8 is less safe: two white pieces attack the squares around it (+0.91).
White's pieces and pawns stand on better squares (+0.39).
White's pieces are more mobile: 26 safe squares against 22 (+0.19).
```

- Values are in pawns from White's point of view: `+` is good for White, `-` for Black.
- The first line and the reasons come from the evaluation alone. It is wrong when a piece hangs or an
  exchange is half finished. So a short search checks the verdict, and a second line follows if it
  finds a mate or comes to a clearly different result:

  ```
  explain
  White has a decisive advantage (+4.27 without a search).
  A short search sees it differently: Black is slightly better (-0.66).
  ```

- Use `hint` for the best move and `threat` for what the opponent wants to do.
- Terms worth less than 0.15 pawns are left out. The details after the colon (weak pawns, passed
  pawns, attacked pieces, open files) come from the board; there are at most three per sentence.
- A safe square is one the piece attacks that no piece of its own side occupies and no enemy pawn
  attacks. The worst piece is the knight, bishop, rook or queen with the lowest value for
  square and mobility. It is only named if that value is clearly negative.
- In drawish endgames a line says how much of the advantage counts, as `Draw scale` in `eval`.
- If the game is over, only the result is shown. To compare two moves, use `why <move>`.

## Explanations in German

With the option `Language` set to `German`, `explain`, `why` and `hint` (also `hint 1` to `hint 3`)
answer in German:

```
setoption name Language value German
fen 6k1/5ppp/8/8/8/8/5PPP/R5K1 w - - 0 1
hint 1
Thema: Matt in 1
hint 2
Figur: Turm auf a1
hint 3
Tipp: Ra8# (a1a8), Wert #1
```

- To keep the setting, write `Language = German` into `sice.ini`. For a single call use
  `sice --option Language=German explain "<FEN>"`.
- The statements, numbers and moves are the same in both languages. Moves keep the English piece
  letters (`Nf3`), because SiCE also reads them that way.
- All other output stays English, for example `eval`, `threat`, `train` and `annotate`.
