<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Playing-on-Lichess-lichess-bot)

SiCE kann über [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot) (Python, läuft unter
macOS, Linux und Windows) öffentliche Partien auf Lichess spielen. lichess-bot spricht UCI mit SiCE;
Profil und Stärke werden als UCI-Optionen gesetzt.

SiCE hat dort einen eigenen Bot, [Silitho](https://lichess.org/@/Silitho). Seine laufende Partie
kannst du auf der [Live-Seite](https://silitho.github.io/SiCE/de/live.html) verfolgen. Sie zeigt die
geschlagenen Figuren, die Wertungen und die Tagesbilanz des Bots, und SiCE bewertet die Stellungen
in deinem Browser.

1. Lege ein Lichess-Konto für den Bot an und mach daraus ein Bot-Konto (ein API-Token mit dem
   Recht `bot:play`, dann das im Wiki von lichess-bot beschriebene Upgrade; das Upgrade lässt sich
   nicht rückgängig machen, und das Konto darf vorher keine Partien gespielt haben).
2. Installiere lichess-bot nach seiner README und kopiere `config.yml.default` nach `config.yml`.
3. Kopiere das Programm `sice` und den Ordner `profiles/` nach `lichess-bot/engines/` (oder zeige
   mit `engine.dir` auf den SiCE-Ordner).
4. Stelle den Engine-Teil von `config.yml` ein, zum Beispiel ein „menschliches“ Profil mit etwa 1800
   Elo:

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
    Personality: "Tal"          # ein Name aus der Liste Personality (uci zeigt sie)
    UCI_LimitStrength: true
    UCI_Elo: 1800
    Move Overhead: 300          # Netzverzögerung auf Lichess
    SyzygyPath: "/path/to/syzygy"   # wahlweise
```

5. Starte mit `python3 lichess-bot.py`. Der Teil `challenge` in `config.yml` bestimmt, welche
   Bedenkzeiten und Varianten angenommen werden; SiCE spielt `standard` und `chess960`
   (`UCI_Chess960` setzt lichess-bot).

Hinweise:

- Nimm für Lichess `Move Overhead` 200–500 ms; ohne ihn kann SiCE in Bullet auf Zeit verlieren.
- Für volle Stärke lass `Personality`, `UCI_LimitStrength` und `UCI_Elo` weg.
- lichess-bot hat eigene Einstellungen für Buch und Tablebases (`polyglot`, `online_moves`,
  `lichess_bot_tbs`). Nimm entweder diese oder die von SiCE (`OwnBook`, `MainBookFile`,
  `SyzygyPath`), nicht beides, damit klar ist, wer einen Zug gewählt hat.
- Eine Startdatei `sice.ini` neben dem Programm wird ebenfalls gelesen (siehe
  [Startdatei](https://github.com/silitho/SiCE/wiki/SiCE-starten#startdatei-siceini)); Optionen in `config.yml` haben Vorrang.
