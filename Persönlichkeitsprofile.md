<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Personality-profiles)

`setoption name PersonalityFile value <file>` lädt ein Rodent-IV-Persönlichkeitsprofil unverändert.
Ein Profil ist eine Textdatei mit je einem `setoption name <Name> value <Value>` pro Zeile; leere
Zeilen und Zeilen, die mit `;` oder `#` beginnen, werden ignoriert. Im Konsolenmodus nimm
`profile <file>`.

- **Suchpfad:** ein absoluter Pfad; sonst relativ zum Arbeitsverzeichnis; sonst im Ordner
  `profiles/` neben dem SiCE-Programm.
- **Die Gegner im Steckbrief:** Zu jedem der 40 Profile gibt es ein kurzes Porträt mit seinem Stil
  in Zahlen in der
  [Dokumentation](https://silitho.github.io/SiCE/de/docs.html#opponent-profiles) und im
  [Wiki](https://github.com/silitho/SiCE/wiki/Gegner-Steckbriefe).
- **Zuerst zurücksetzen:** Bevor ein Profil geladen wird, gehen alle Profiloptionen auf ihre
  Standardwerte zurück: die Bewertungsparameter und `UCI_LimitStrength`, `UCI_Elo`, `NpsLimit`,
  `EvalBlur`, `SearchSkill`, `Selectivity`, `SlowMover`, `Contempt`, `BookFilter`, `MainBookFile`,
  `GuideBookFile`, `UseBook`, `HumanErrors`, `MoveError`, `BlunderError`, `BlunderPercent`. Spätere
  Zeilen haben Vorrang; ein `setoption` nach dem Profil überschreibt den Wert des Profils.
- **Auswahlliste:** Die Option `Personality` listet die Profile, gelesen beim Start von SiCE. Die
  Wahl eines Eintrags lädt es wie `PersonalityFile`; `<none>` ändert nichts. Gibt es
  `profiles/basic.ini` (Rodents Liste der Persönlichkeits-Sets, mit SiCE ausgeliefert), zeigt die
  Liste die Namen des aktiven Sets (`USE_PERSONALITY_SET_NO`, ab 0 gezählt; Sets `all`, `distinct`,
  `famous`); ohne sie alle `*.txt`-Dateien in `profiles/` nach Dateinamen. Entferne in `basic.ini`
  das `;` vor `GUI_PERSONALITYSET`, um die Option `PersonalitySet` zu bekommen, die das Set
  umschaltet; die Oberfläche muss die Optionen neu lesen (Engine neu starten), um die neue Liste zu
  zeigen. Andere Rodent-Anweisungen in `basic.ini` werden ignoriert.
- **Anti-Mensch-Profil:** `profiles/antihuman.txt` (`Personality` = `Antihuman`) ist das eigene
  Profil von SiCE für Partien gegen Menschen. Es steuert offene, taktische Stellungen mit vielen
  Figuren an: Contempt 15, es behält Dame und Türme (`KeepQueen` 15, `KeepRook` 6) und bewertet
  Angriff, Beweglichkeit, Figurendruck und offene Linien etwas höher. Im Selbstspiel bei Tiefe 6
  (`fingerprint antihuman games 40`) remisiert es halb so oft wie die Standardwerte (10 % statt
  20 %), tauscht weniger und opfert mehr. Gegen Engines ist es nicht stärker: 300 Partien gegen die
  Standardwerte ergaben −21 ± 30 Elo.
- **Endspiel-Profil:** `profiles/endgame.txt` (`Personality` = `Endgame`) sucht Abtausch und
  Vereinfachung: negative Behalte-Werte (`KeepQueen` −120, `KeepRook` −40, `KeepKnight` und
  `KeepBishop` −25), weniger Königsangriff und mehr Gewicht auf Freibauern. In 240 Testpartien gegen
  die Standardwerte (4000 Knoten je Zug) waren die Damen in 83 % der Partien bis Zug 30 vom Brett,
  mit den Standardwerten oder `rubinstein` etwa in der Hälfte. Der Abtausch kostet Stärke:
  −81 ± 38 Elo in diesen Partien. Ein guter Sparringspartner zum Üben von Endspielen.
- **Swindler-Profil:** `profiles/swindler.txt` (`Personality` = `Swindler`) sucht spekulative
  Verwicklungen: Contempt 40, es behält seine Figuren (`KeepQueen` 40, `KeepRook` 10), zählt Material
  geringer (`Material` 88) und bewertet Königsangriff, Bauernsturm und Aktivität höher. Im
  Selbstspiel (`fingerprint swindler games 100`) opfert es öfter als die Standardwerte (4,2 statt 2,6
  je 100 Halbzüge), tauscht weniger (4,5 statt 6,3) und remisiert seltener (11 % statt 19 %). Gegen
  die Standardwerte erzielte es −29 ± 41 Elo in 240 Partien. Das Profil ist unabhängig von der
  Option `Swindle`, die nur bei Tablebase-Remis und -Verlust wirkt.
- **Unbekannte Optionen** (zum Beispiel `RiskyDepth`) werden stillschweigend ignoriert;
  `Personality` und `PersonalityFile` innerhalb eines Profils werden ebenfalls ignoriert (keine
  verschachtelten Profile).
- **Fehlerhafte Zeilen** werden mit `info string warning: <file> line <n>: …` übersprungen (zum
  Beispiel eine Zeile ohne Wert). Der Rest des Profils wird trotzdem geladen.
- **Fehlende Datei:** `info string error: personality file not found: <file>`; nichts ändert sich.
- `setoption name PersonalityFile value <empty>` setzt alle Profiloptionen auf ihre Standardwerte
  zurück (volle Stärke).
- **Ein Profil prüfen:** `checkprofile <file>` (UCI, Konsole oder `sice checkprofile <file>`) liest
  ein Profil, ohne es zu laden, und meldet jedes Problem als `info string checkprofile: line <n>: …`:
  unbekannte Optionen mit dem nächsten gültigen Namen
  (`unknown option PawnShieldd (did you mean PawnShield?)`), Werte außerhalb des Bereichs oder
  ungültig, fehlende Werte, doppelt gesetzte Optionen und unlesbare Zeilen. Am Ende steht
  `info string checkprofile: no problems` oder `… <n> problems`. Das Laden eines Profils arbeitet
  wie oben beschrieben; unbekannte Optionen wie Rodents `RiskyDepth` werden hier gemeldet, schaden
  aber nicht.
- **Stil-Fingerabdruck:** `fingerprint <profile> [games <n>] [depth <n>] [seed <n>]` (UCI, Konsole
  oder `sice fingerprint <profile>`) zeigt, ob ein Profil wirklich anders spielt. SiCE spielt `games`
  Partien gegen sich selbst (Standard 20) bei fester `depth` (Standard 6) aus zufälligen Eröffnungen
  von sechs Halbzügen (`seed`, Standard 1), einmal mit den Standardeinstellungen und einmal mit dem
  Profil auf beiden Seiten, und stellt die Zahlen nebeneinander: mittlere Partielänge, Remisquote,
  Schlagzüge, Abtausche (Wiederschläge), Schachgebote, Bauernsturmzüge (Bauernvorstöße in die
  gegnerische Hälfte neben dem gegnerischen König) und Opfer (Züge, die nach statischem Abtausch
  Material verlieren) je 100 Halbzüge, wie oft und in welchem Zug die Seiten rochierten. Die letzten
  fünf Zeilen messen die Aggressivität nach den Definitionen des EAS-Werkzeugs (Engine
  Aggressiveness Statistics) von Stefan Pohl:
  - *Wins with a sacrifice:* Anteil der gewonnenen Partien, in denen der Sieger mindestens 8
    Halbzüge lang um 1 Bauerneinheit oder mehr im Materialrückstand war (Bauer 1, Springer und
    Läufer 3, Turm 5, Dame 9). Fehlen nur Bauern, braucht es zwei Bauern oder einen Bauern für 12
    Halbzüge.
  - *Early sacs:* Anteil dieser Opfer, die früh in der Partie gebracht wurden.
  - *Short wins:* Anteil der gewonnenen Partien, die mindestens 15 Züge kürzer als der Schnitt waren.
  - *Bad draws:* Anteil der Remis, aus Sicht jeder Seite, die vor dem Endspiel endeten oder nachdem
    die Seite Material gewonnen hatte. Remis, in denen die Seite selbst zurücklag, gelten nicht als
    schlecht.
  - *Average length of won games* in Zügen.

  Die Grenzen für früh und kurz folgen aus der mittleren Länge aller gewonnenen Partien beider Läufe
  und stehen in der Tabelle. `-` heißt, es gab keine Partie zu zählen. Nimm für diese Zeilen
  mindestens 100 Partien: Bei 20 beruhen sie auf wenigen Siegen und Remis. SiCE beendet klar
  entschiedene Partien früh, vergleiche die Werte also nur mit anderen `fingerprint`-Läufen, nicht
  mit veröffentlichten EAS-Listen. `<profile>` ist eine Datei oder ein Name aus `profiles/` mit oder
  ohne `.txt`. Das zuvor aktive Profil wird danach wiederhergestellt. Fortschrittszeilen
  `info string fingerprint: <profile> game <n>/<games>`. Beispiel: `sice fingerprint tal games 40`.

## Stil eines Spielers

`playerstyle <pgn> <player> [positions <n>] [depth <n>]` (UCI, Konsole oder `sice playerstyle …`)
hilft dir, dich auf einen Gegner vorzubereiten. Es misst, wie ein Spieler in den Partien einer
PGN-Datei spielt, und nennt die Persönlichkeitsprofile, die ihm am nächsten kommen:

```
sice playerstyle games.pgn "Carlsen, Magnus"
```

- **Name:** Groß- und Kleinschreibung, Satzzeichen und Reihenfolge der Wörter sind egal, aber jedes
  Wort muss im Namen der PGN-Datei vorkommen. Eine Initiale steht für das ganze Wort: `Carlsen, M`
  findet `Carlsen, Magnus` und umgekehrt. Die Zeile `Player:` listet die gefundenen Schreibweisen,
  sodass du sofort siehst, ob Partien eines zweiten Spielers dazugeraten sind.
- **Stilkennzahlen:** die Zeilen von `fingerprint`, einmal für den Spieler und einmal für die Gegner
  in denselben Partien. Die Quoten zählen je 100 eigene Züge.
- **Ähnliche Profile:** SiCE nimmt bis zu `positions` Stellungen (Standard 1000) gleichmäßig aus den
  Partien, nach Zug 8 und nur dort, wo der Spieler eine Wahl hatte. Jedes Profil in `profiles/`
  durchsucht sie bei fester `depth` (Standard 5). Die Liste zeigt die fünf Profile, die am häufigsten
  den Zug des Spielers wählen, und zum Vergleich den Durchschnitt aller Profile. `positions 0`
  überspringt diesen Teil. Zahlen außerhalb der erlaubten Bereiche (`positions` 0–100000, `depth`
  1–20), auch negative, werden auf den nächsten erlaubten Wert gesetzt.
- **Wie sicher ist das?** Profile stimmen in den meisten Stellungen überein, daher liegen die Werte
  dicht beieinander. Die letzte Zeile sagt, über wie viele Profile der Vorsprung des ersten Zufall
  sein kann. In einem Test mit acht Profilen, die je 24 Partien spielten (800 Stellungen), kam das
  richtige Profil dreimal von acht auf Platz eins und fünfmal unter die ersten zwei; Marshall landete
  in der Mitte der Liste. Lies das Ergebnis also als Hinweis und nimm so viele Partien, wie du
  kannst. Bei menschlichen Spielern zeigt die Liste vor allem, welche Profile gut spielen: In 17 470
  Stellungen aus Partien von Tal wählte das Profil `tal` seinen Zug in 35,0 %, die Standardwerte in
  38,0 %. Von den Profilen `tal`, `petrosian`, `karpov` und `kasparov` kam bei allen vier Spielern
  `karpov` auf Platz eins.
- Partien ohne Ergebnis, Chess960-Partien und Partien einer anderen Variante werden übersprungen.
  Das zuvor aktive Profil wird danach wiederhergestellt; die Hashtabelle wird geleert.

Zum Üben lade das Profil (`setoption name PersonalityFile value …`) zusammen mit einem Buch aus den
Eröffnungen des Spielers (`makebook … player …`).
