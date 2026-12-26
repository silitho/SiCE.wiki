<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Auf-Lichess-spielen-lichess-bot)

SiCE can play public games on Lichess through
[lichess-bot](https://github.com/lichess-bot-devs/lichess-bot) (Python, runs on macOS, Linux and
Windows). lichess-bot talks UCI to SiCE; profile and strength are set as UCI options.

SiCE has its own bot there, [Silitho](https://lichess.org/@/Silitho). You can watch its current game
on the [live page](https://silitho.github.io/SiCE/live.html). It shows the captured pieces, the bot’s
ratings and today’s results, and SiCE rates the positions in your browser.

1. Create a Lichess account for the bot and turn it into a bot account (an API token with the
   scope `bot:play`, then the upgrade described in the lichess-bot wiki; the upgrade cannot be
   undone and the account must not have played games before).
2. Install lichess-bot as described in its README and copy `config.yml.default` to `config.yml`.
3. Copy the `sice` program and the folder `profiles/` into `lichess-bot/engines/` (or point
   `engine.dir` to the SiCE folder).
4. Set the engine part of `config.yml`, for example a "human" profile at about 1800 Elo:

```yaml
token: "<your bot token>"
engine:
  dir: "./engines/"
  name: "sice"
  protocol: "uci"
  ponder: true
  uci_options:
    Threads: 2
    Hash: 256
    Personality: "Tal"          # a name from the Personality list (uci shows it)
    UCI_LimitStrength: true
    UCI_Elo: 1800
    Move Overhead: 300          # network delay on Lichess
    SyzygyPath: "/path/to/syzygy"   # optional
```

5. Start it with `python3 lichess-bot.py`. The `challenge` part of `config.yml` decides which
   time controls and variants are accepted; SiCE plays `standard` and `chess960`
   (`UCI_Chess960` is set by lichess-bot).

Hints:

- Use `Move Overhead` 200–500 ms for Lichess; without it SiCE may lose on time in bullet.
- For full strength leave out `Personality`, `UCI_LimitStrength` and `UCI_Elo`.
- lichess-bot has its own book and tablebase settings (`polyglot`, `online_moves`,
  `lichess_bot_tbs`). Use either those or SiCE's own (`OwnBook`, `MainBookFile`, `SyzygyPath`),
  not both, so that it is clear which one chose a move.
- A startup file `sice.ini` next to the program is read as well (see
  [Startup file](https://github.com/silitho/SiCE/wiki/Starting-SiCE#startup-file-siceini)); options in `config.yml` win.
