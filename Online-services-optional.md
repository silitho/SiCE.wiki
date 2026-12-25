<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Online-Dienste-optional)

Only in builds made with `cmake -DSICE_ONLINE=ON` (needs libcurl; the standard build has no
network code and does not show these options). All three options are off by default; with them
off SiCE never opens a network connection.

- **When SiCE asks:** only for a game move (`go` with a clock or `movetime`), not for `go depth`,
  `nodes`, `mate`, `searchmoves`, `infinite` or `ponder`, not with `MultiPV` > 1, not in Chess960
  and not with less than 5 s on its own clock.
- **Order:** local book, then `OnlineSyzygy`, then `OnlineBook`, then the normal search.
- **`OnlineSyzygy`** asks `tablebase.lichess.ovh` for positions with at most 7 pieces, no castling
  rights, and more pieces than the local Syzygy tables cover. SiCE plays the best move and reports
  `info string online syzygy: <result> dtz <n>`.
- **`OnlineBook`** asks chessdb.cn (`querybest`) up to move number `OnlineBookLimit` and reports
  `info string online book: <move>`. After the first position without an answer SiCE stops asking
  until the next `ucinewgame`.
- **Failures:** each request waits at most 1 s. On any error, timeout or illegal answer SiCE
  searches normally; the waiting time is taken from its clock. Requests are sent one at a time;
  after an HTTP 429 answer (too many requests) the service is not asked for 60 s.
- **Testing:** the environment variables `SICE_CHESSDB_URL` and `SICE_LICHESS_TB_URL` replace the
  service addresses, for example with a local test server.
- **Terms of use:** Lichess allows API use in own applications within reasonable limits (one
  request at a time, one minute pause after HTTP 429). chessdb.cn publishes no terms; please use
  it considerately.
