<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Persönlichkeitsprofile)

`setoption name PersonalityFile value <file>` loads a Rodent IV personality profile unchanged.
A profile is a text file with one `setoption name <Name> value <Value>` per line; empty lines
and lines starting with `;` or `#` are ignored. In console mode use `profile <file>`.

- **Search path:** an absolute path; otherwise relative to the working directory; otherwise in
  the folder `profiles/` next to the SiCE program.
- **Opponent profiles:** a short portrait of each of the 40 profiles, with its style in numbers, is in the
  [documentation](https://silitho.github.io/SiCE/docs.html#opponent-profiles) and the
  [wiki](https://github.com/silitho/SiCE/wiki/Opponent-profiles).
- **Reset first:** before a profile is loaded, all profile options go back to their defaults:
  the evaluation parameters and `UCI_LimitStrength`, `UCI_Elo`, `NpsLimit`, `EvalBlur`,
  `SearchSkill`, `Selectivity`, `SlowMover`, `Contempt`, `BookFilter`, `MainBookFile`,
  `GuideBookFile`, `UseBook`, `HumanErrors`, `MoveError`, `BlunderError`, `BlunderPercent`. Later lines win; a `setoption` after the profile overrides the profile value.
- **Drop-down list:** the option `Personality` lists the profiles, read when SiCE starts. Choosing
  one loads it like `PersonalityFile`; `<none>` changes nothing. If `profiles/basic.ini` exists
  (Rodent's list of personality sets, shipped with SiCE), the list shows the names of the active
  set (`USE_PERSONALITY_SET_NO`, counted from 0; sets `all`, `distinct`, `famous`); without it,
  all `*.txt` files in `profiles/` by file name. Remove the `;` before `GUI_PERSONALITYSET` in
  `basic.ini` to get the option `PersonalitySet`, which switches the set; the GUI must read the
  options again (restart the engine) to show the new list. Other Rodent directives in
  `basic.ini` are ignored.
- **Anti-human profile:** `profiles/antihuman.txt` (`Personality` = `Antihuman`) is SiCE's own
  profile for games against people. It steers towards open, tactical positions with many pieces:
  contempt 15, it keeps the queen and rooks (`KeepQueen` 15, `KeepRook` 6) and values attack,
  mobility, piece pressure and open lines a little higher. In self-play at depth 6
  (`fingerprint antihuman games 40`) it draws half as often as the defaults (10 % instead of
  20 %), trades less and sacrifices more. Against engines it is not stronger: 300 games
  against the defaults gave −21 ± 30 Elo.
- **Endgame profile:** `profiles/endgame.txt` (`Personality` = `Endgame`) seeks trades and
  simplification: negative keep values (`KeepQueen` −120, `KeepRook` −40, `KeepKnight` and
  `KeepBishop` −25), less king attack and more weight for passed pawns. In 240 test games
  against the defaults (4000 nodes per move) the queens were off the board by move 30 in 83 %
  of the games, compared with about half with the defaults or with `rubinstein`. The trades cost
  strength: −81 ± 38 Elo in these games. A good sparring partner for endgame practice.
- **Swindler profile:** `profiles/swindler.txt` (`Personality` = `Swindler`) seeks speculative
  complications: contempt 40, it keeps its pieces (`KeepQueen` 40, `KeepRook` 10), counts
  material less (`Material` 88) and values king attack, pawn storms and activity more. In
  self-play (`fingerprint swindler games 100`) it sacrifices more often than the defaults (4.2
  instead of 2.6 per 100 plies), trades less (4.5 instead of 6.3) and draws less (11 % instead
  of 19 %). Against the defaults it scored −29 ± 41 Elo in 240 games. The profile is
  independent of the option `Swindle`, which only acts in tablebase draws and losses.
- **Unknown options** (for example `RiskyDepth`) are ignored silently; `Personality` and
  `PersonalityFile` inside a profile are ignored too (no nested profiles).
- **Faulty lines** are skipped with `info string warning: <file> line <n>: …` (for example a
  line without a value). The rest of the profile is still loaded.
- **Missing file:** `info string error: personality file not found: <file>`; nothing changes.
- `setoption name PersonalityFile value <empty>` resets all profile options to their defaults
  (full strength).
- **Checking a profile:** `checkprofile <file>` (UCI, console or `sice checkprofile <file>`)
  reads a profile without loading it and reports each problem as
  `info string checkprofile: line <n>: …`: unknown options with the closest valid name
  (`unknown option PawnShieldd (did you mean PawnShield?)`), values out of range or invalid,
  missing values, options set twice and unreadable lines. It ends with
  `info string checkprofile: no problems` or `… <n> problems`. Loading a profile still
  works as described above; unknown options such as Rodent's `RiskyDepth` are reported here
  but stay harmless.
- **Style fingerprint:** `fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` (UCI,
  console or `sice fingerprint <profile>`) shows whether a profile really plays differently.
  SiCE plays `games` self-play games (default 20) at fixed `depth` (default 6) from random
  six-ply openings (`seed`, default 1), once with the default settings and once with the
  profile on both sides, and prints the numbers side by side: average game length, draw rate,
  captures, exchanges (recaptures), checks, pawn storm moves (pawn advances into the enemy
  half next to the enemy king) and sacrifices (moves that lose material by static exchange)
  per 100 plies, how often and on which move the sides castled. The last five rows measure
  aggressiveness with the definitions of the EAS tool (Engine Aggressiveness Statistics) by
  Stefan Pohl:
  - *Wins with a sacrifice:* share of the won games in which the winner was behind in material
    for at least 8 plies, by 1 pawn unit or more (pawn 1, knight and bishop 3, rook 5, queen 9).
    If only pawns are missing, it takes two pawns, or one pawn for 12 plies.
  - *Early sacs:* share of these sacrifices that were made early in the game.
  - *Short wins:* share of the won games that were at least 15 moves shorter than the average.
  - *Bad draws:* share of the draws, seen from each side, that ended before the endgame or after
    the side had won material. Draws in which the side itself was behind do not count as bad.
  - *Average length of won games* in moves.

  The limits for early and short follow from the average length of all won games of both runs
  and are shown in the table. `-` means that there was no game to count. Use 100 games or more
  for these rows: with 20 games they rest on a handful of wins and draws. SiCE ends clearly
  decided games early, so compare the values only with other `fingerprint` runs, not with
  published EAS lists. `<profile>` is a file or a
  name from `profiles/` with or without `.txt`. The profile that was active before is
  restored afterwards. Progress lines `info string fingerprint: <profile> game <n>/<games>`.
  Example: `sice fingerprint tal games 40`.

## Style of a player

`playerstyle <pgn> <player> [positions <n>] [depth <n>]` (UCI, console or `sice playerstyle …`)
helps you to prepare for an opponent. It measures how a player plays in the games of a PGN file
and names the personality profiles that come closest:

```
sice playerstyle games.pgn "Carlsen, Magnus"
```

- **Name:** upper and lower case, punctuation and the order of the words do not matter, but every
  word must occur in the name of the PGN file. An initial stands for the full word:
  `Carlsen, M` finds `Carlsen, Magnus`, and the other way round. The line `Player:` lists the
  spellings found, so you see at once if the games of a second player slipped in.
- **Style numbers:** the rows of `fingerprint`, once for the player and once for the opponents in
  the same games. The rates count per 100 of their own moves.
- **Similar profiles:** SiCE takes up to `positions` positions (default 1000) evenly from the
  games, after move 8 and only where the player had a choice. Every profile in `profiles/`
  searches them at fixed `depth` (default 5). The list shows the five profiles that choose the
  player's move most often, and the average of all profiles for comparison. `positions 0` skips
  this part. Numbers outside the allowed ranges (`positions` 0–100000, `depth` 1–20), negative
  ones included, are set to the nearest allowed value.
- **How sure is it?** Profiles agree with each other in most positions, so the values lie close
  together. The last line says over how many profiles the lead of the first one may be chance.
  In a test with eight profiles that each played 24 games (800 positions), the right profile
  came first three times out of eight and was among the first two five times; Marshall ended up
  in the middle of the list. So read the result as a hint, and use as many games as you can.
  For human players the list mostly shows which profiles play well: in 17,470 positions from games
  of Tal, the profile `tal` chose Tal's move in 35.0 %, the default values in 38.0 %. Of the
  profiles `tal`, `petrosian`, `karpov` and `kasparov`, `karpov` came first for all four players.
- Games without a result, Chess960 games and games with another variant are skipped. The profile
  that was active before is restored afterwards; the hash table is cleared.

To practise, load the profile (`setoption name PersonalityFile value …`) together with a book of
the player's openings (`makebook … player …`).
