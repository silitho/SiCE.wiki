<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/UCI-options)

Bei den Optionsnamen ist Groß- und Kleinschreibung egal. Spin-Werte außerhalb des Bereichs, auch
sehr große, werden auf den nächsten gültigen Wert begrenzt (mit einem `info string warning`).
`<empty>` heißt leere Zeichenkette.

| Option | Typ | Standard | Bereich | Wirkung |
| :-- | :-- | :-- | :-- | :-- |
| `Hash` | spin | 64 | 1–65536 MB | Größe der Transpositionstabelle. |
| `Threads` | spin | 1 | 1–256 | Zahl der Suchthreads (Lazy SMP). |
| `NumaPolicy` | combo | `auto` | auto, none | `auto` bindet die Suchthreads an die NUMA-Knoten großer Mehrprozessorrechner (nur bei mehr als einem Knoten); `none` überlässt das dem System (siehe *Große Rechner*). |
| `Large Pages` | check | true | – | Hashtabelle in großen Speicherseiten, wo das System sie bietet (siehe *Große Rechner*). |
| `Clear Hash` | button | – | – | Leert die Transpositionstabelle. |
| `Hash File` | string | `sice.hash` | path | Datei für `Save Hash to File` und `Load Hash from File`. |
| `Save Hash to File` | button | – | – | Schreibt die ganze Hashtabelle in `Hash File` (nicht während einer Suche). |
| `Load Hash from File` | button | – | – | Liest die Hashtabelle aus `Hash File`; die Tabelle übernimmt die in der Datei gespeicherte Größe. |
| `Never Clear Hash` | check | false | – | `ucinewgame` behält die Hashtabelle (für lange Analysen). |
| `MultiPV` | spin | 1 | 1–256 | Zahl der gezeigten Hauptvarianten. |
| `MultiPV_cp` | spin | 0 | 0–10000 | Mit `MultiPV` > 1: Varianten, die um mehr als so viele Centipawns schlechter als die beste sind, werden nicht gezeigt. 0 = alle zeigen. |
| `FiftyMoveDistance` | spin | 50 | 5–50 | Für die Analyse: Die Suche wertet eine Stellung nach so vielen Zügen ohne Schlag- oder Bauernzug als remis (50 = die normale Regel). Zeigt früh, welche Vorteile sich nicht verwerten lassen. |
| `White Contempt` | check | false | – | `Contempt` zählt aus Sicht von Weiß statt der Seite von SiCE, sodass die Bewertung nicht zwischen den Zügen einer Analyse springt. Gilt dann auch mit `UCI_AnalyseMode`. |
| `Detect Fortress` | check | false | – | Für die Analyse: meldet, wenn ein Vorteil wohl nicht zu gewinnen ist, weil der Verteidiger eine Festung hat (siehe *Suchausgabe*). Suche und Bewertung bleiben gleich. |
| `Avoid Repetitions` | check | false | – | Für die Analyse: In gewonnener Stellung zieht die gewinnende Seite in den Varianten ihre Figuren nicht hin und her (siehe *Suchausgabe*). Kann die Triangulation übersehen, also nicht für Bauernendspiele verwenden. |
| `Ponder` | check | false | – | Sagt der Oberfläche, dass SiCE pondern kann. |
| `Can resign` | check | false | – | Im Konsolen- und XBoard-Modus gibt SiCE auf, wenn seine letzten drei Suchen alle bei −`Resign threshold` oder darunter lagen. Im UCI-Modus entscheidet die Oberfläche. |
| `Resign threshold` | spin | 700 | 100–10000 cp | Bewertung für `Can resign`. |
| `Move Overhead` | spin | 50 | 0–5000 ms | Sicherheitsabstand je Zug für Verzögerungen durch Oberfläche und Netz. |
| `Minimum Thinking Time` | spin | 20 | 0–5000 ms | Mit Uhr (`wtime`/`btime`) plant SiCE mindestens so viel Zeit je Zug ein, wenn die Restzeit es erlaubt. Ein einziger legaler Zug wird trotzdem sofort gespielt. |
| `nodestime` | spin | 0 | 0–10000 | Knoten je Millisekunde. Bei > 0 zählt die Zeiteinteilung mit Uhr durchsuchte Knoten statt echter Zeit (Knoten / `nodestime` = Millisekunden), sodass Testläufe unabhängig von der Rechnerlast wiederholbar sind. 0 = echte Zeit. |
| `UCI_Chess960` | check | false | – | Chess960-Modus (X-FEN und Shredder-FEN, Rochade als „König schlägt Turm“). |
| `UCI_LimitStrength` | check | false | – | Begrenzt die Spielstärke auf `UCI_Elo`. |
| `UCI_Elo` | spin | 2800 | 800–2800 | Ziel-Elo bei begrenzter Stärke. |
| `HumanErrors` | check | false | – | Bei begrenzter Stärke: menschenähnliche Fehler nach `UCI_Elo` (Wissensverlust und ein Fehlerfenster bei der Zugwahl, mehr Fehler in Zeitnot, siehe *Spielstärke und Stil*). |
| `MoveError` | spin | 0 | 0–1000 | Fehlerfenster in cp für die Zugwahl; 0 = nach `HumanErrors` (oder aus). |
| `BlunderError` | spin | 0 | 0–2000 | Größeres Fehlerfenster in cp, mit Wahrscheinlichkeit `BlunderPercent` benutzt; 0 = nach `HumanErrors` (oder aus). |
| `BlunderPercent` | spin | 0 | 0–100 | Wahrscheinlichkeit in %, `BlunderError` statt `MoveError` zu verwenden; 0 = nach `HumanErrors` (oder aus). |
| `SimulateThinkingTime` | check | true | – | Bei begrenzter Stärke und Uhr zieht SiCE einfache Züge schnell und überlegt bei schweren länger (siehe *Spielstärke und Stil*). |
| `Adaptive Strength` | check | false | – | Bei begrenzter Stärke passt sich `UCI_Elo` während der Partie an: schwächer, wenn SiCE klar besser steht, stärker, wenn es klar schlechter steht (siehe *Spielstärke und Stil*). |
| `Adapt Between Games` | check | false | – | Bei begrenzter Stärke spielt SiCE nach einer gewonnenen Partie 50 Elo schwächer und nach einer verlorenen 50 Elo stärker (siehe *Spielstärke und Stil*). |
| `StrengthFile` | string | `sice-strength.lrn` | path | Datei mit der durch `Adapt Between Games` erreichten Stärke (wird bei Bedarf angelegt). |
| `OwnBook` | check | false | – | Das Eröffnungsbuch benutzen. |
| `MainBookFile` | string | `<empty>` | path | Hauptbuch (Polyglot). `BookFile` ist ein anderer Name dafür. |
| `GuideBookFile` | string | `<empty>` | path | Führungsbuch (Polyglot), wird vor dem Hauptbuch gefragt. |
| `BookFilter` | spin | 20 | 0–100 % | Verwirft Buchzüge unter diesem Anteil am Gesamtgewicht. |
| `BookBestMove` | check | false | – | Immer den Buchzug mit dem höchsten Gewicht spielen. |
| `UseBook` | check | true | – | Rodent-Option: false schaltet das Buch auch bei `OwnBook` ab (ein Profil kann sie setzen). |
| `VerboseBook` | check | false | – | Gibt alle Buchzüge der Stellung mit Gewicht und Anteil aus (`info string book …`). |
| `BookDepth` | spin | 0 | 0–500 | Das Buch nur bis zu so vielen Halbzügen der Partie benutzen (0 = keine Grenze). |
| `BookLearning` | check | false | – | Buchlernen: Spätere Partien bevorzugen Buchzüge, die zu guten Stellungen führten (siehe *Eröffnungsbuch*). |
| `BookLearnFile` | string | `sice.lrn` | path | Datei mit den gelernten Buchdaten (wird bei Bedarf angelegt). |
| `PositionLearning` | check | false | – | Stellungslernen: merkt sich Stellungen, in denen die Bewertung abstürzte, und meidet sie später (siehe *Stellungslernen*). |
| `PositionLearnFile` | string | `sice-positions.lrn` | path | Datei mit den gelernten Stellungen (wird bei Bedarf angelegt). |
| `PositionLearnMargin` | spin | 50 | 10–1000 cp | Bewertungsabfall zwischen zwei eigenen Zügen, ab dem eine Stellung gelernt wird. |
| `SyzygyPath` | string | `<empty>` | path(s) | Syzygy-Ordner, getrennt durch `:` (macOS/Linux) oder `;` (Windows). |
| `SyzygyProbeDepth` | spin | 1 | 1–100 | Mindest-Resttiefe für Abfragen in der Suche bei so vielen Steinen wie die größte nutzbare Tabelle; kleinere Endspiele werden immer abgefragt. 8 ist ein guter Wert für langsame Laufwerke. |
| `SyzygyProbeLimit` | spin | 7 | 0–7 | Größte Steinzahl, die abgefragt wird; 0 schaltet die Tablebases ab, ohne sie zu entladen. |
| `Syzygy50MoveRule` | check | true | | Die 50-Züge-Regel beachten; aus: „cursed wins“ und „blessed losses“ zählen als Gewinn und Verlust. |
| `Swindle` | check | false | | Bei Tablebase-Remis oder -Verlust unter den Zügen, die das Ergebnis halten (oder am längsten widerstehen), den mit den meisten praktischen Chancen wählen. Nur in Partien, nicht in der Analyse. Siehe [Endspiel-Tablebases](https://github.com/silitho/SiCE/wiki/Endspiel-Tablebases-Syzygy). |
| `Bitbases` | check | true | – | Eingebaute Sieg/Remis/Verlust-Tabellen für bis zu 4 Steine, im Speicher berechnet (siehe *Endspiel-Tablebases*). |
| `PersonalityFile` | string | `<empty>` | path | Lädt ein Rodent-IV-Persönlichkeitsprofil. |
| `OnlineBook` | check | false | – | Nur in Builds mit `SICE_ONLINE`: fragt die Eröffnungsdatenbank chessdb.cn, wenn das lokale Buch keinen Zug hat (siehe *Online-Dienste*). |
| `OnlineBookLimit` | spin | 20 | 0–500 | Nur mit `SICE_ONLINE`: das Online-Buch bis zu dieser Zugnummer fragen (0 = keine Grenze). |
| `OnlineSyzygy` | check | false | – | Nur mit `SICE_ONLINE`: fragt die Lichess-Tablebase für Stellungen mit bis zu 7 Steinen, die die lokalen Tabellen nicht abdecken. |
| `Personality` | combo | `<none>` | profiles | Auswahlliste der Profile in `profiles/` neben dem Programm (Dateinamen ohne `.txt`); das gewählte wird wie mit `PersonalityFile` geladen. `<none>` ändert nichts. |
| `NpsLimit` | spin | 0 | 0–5000000 | Begrenzt die Knoten pro Sekunde (0 = aus). |
| `EvalBlur` | spin | 0 | 0–5000000 | Zufälliges Rauschen auf der Bewertung (0 = aus). |
| `SearchSkill` | spin | 10 | 0–10 | Güte der Suche (10 = voll). |
| `Selectivity` | spin | 175 | 10–500 | Stärke der Verkürzungen in der Suche (Rodent-Standard 175). |
| `SlowMover` | spin | 100 | 10–500 % | Skaliert die Bedenkzeit. |
| `Contempt` | spin | 0 | −500–500 cp | Der Wert eines Remis aus Sicht von SiCE ist −Contempt. |
| `Dynamism` | spin | 100 | 0–200 % | Gewicht des dynamischen Teils der Bewertung (Figurenaktivität, Königssicherheit, Drohungen). Höher = aktiveres, niedriger = statischeres Spiel; siehe *Bewertungsparameter*. |
| `UCI_AnalyseMode` | check | false | – | Setzt die Oberfläche während der Analyse: kein Eröffnungsbuch (lokal oder online) und kein Contempt (`Contempt`, `UCI_Opponent`, `UCI_RatingAdv` werden ignoriert). |
| `PrintPv` | check | true | – | Rodent-Option: false unterdrückt die Zeilen `info depth … pv` und `currmove` (nur `bestmove` wird gesendet). |
| `Taunting` | check | false | – | Nach jeder Suche ein kurzer Kommentar zur Partie als `info string` (siehe *Spielstärke und Stil*). |
| `Language` | combo | `English` | English, German | Sprache von `explain`, `why` und `hint`, siehe [Erklärungen auf Deutsch](https://github.com/silitho/SiCE/wiki/Bewertungsparameter-Namen-von-Rodent-IV#erklärungen-auf-deutsch). |
| `CastleNotation` | combo | `move` | move, O-O, take | Wie im Standardschach die Rochade gesendet wird: `e1g1` (move), `O-O`/`O-O-O` oder König schlägt Turm (`e1h1`, take). Die Eingabe nimmt alle drei an. Chess960 nutzt immer König schlägt Turm. |
| `UCI_ShowWDL` | check | false | – | Ergänzt die `info`-Zeilen um `wdl <win> <draw> <loss>` (Promille) (siehe *Suchausgabe*). |
| `NormalizeEval` | check | false | – | Geeichte Bewertungen: Die gezeigte `score cp` wird so skaliert, dass +1,00 an dieser Stelle der Partie 50 % Gewinnchance bedeutet (siehe *Suchausgabe*). Die Suche selbst bleibt gleich. |
| `Armageddon` | combo | `Off` | Off, White Must Win, Black Must Win | Ein Remis zählt als Niederlage für die Seite, die gewinnen muss (Armageddon-Tiebreaks). |
| `Skill Level` | spin | 20 | 0–20 | Schwächeres Spiel durch Auswahl unter mehreren Varianten (20 = volle Stärke; siehe *Spielstärke und Stil*). |
| `Variety` | spin | 0 | 0–100 cp | Wählt bei voller Stärke zufällig unter fast gleich guten Zügen (0 = aus). |
| `UCI_Opponent` | string | `<empty>` | text | Von der Oberfläche gesendet: `<title> <Elo or none> <computer or human> <name>`. Mit einer Elo passt SiCE seinen Contempt an (siehe *Spielstärke und Stil*). |
| `UCI_RatingAdv` | spin | 0 | −10000–10000 | Elo-Vorsprung von SiCE gegenüber dem Gegner; einmal gesetzt, gilt er statt der Elo in `UCI_Opponent`. |
| `UCI_EngineAbout` | string | version, author, license, project page | – | Angaben über SiCE, die eine Oberfläche zeigen kann. Nur lesbar: Setzen hat keine Wirkung. |
| `RandomSeed` | spin | 0 | 0–2147483647 | 0 = neuer Zufallsstartwert je Partie; sonst fester Startwert für alle Zufallsentscheidungen (wiederholbare Tests). |
| `Debug Log File` | string | `<empty>` | path | Protokolliert alle Eingaben (`>>`) und Ausgaben (`<<`) mit Zeitstempel. |
| `Minimal Reporting` | spin | 0 | 0–100 | Keine `info`-Zeilen für Suchtiefen unter diesem Wert (0 = alle Zeilen); siehe *Suchausgabe*. |
| `Tactical Mode` | check | false | – | Analysemodus mit weniger Beschneidung, für Kombinationen, die die normale Suche übersieht: kein Razoring, Reverse Futility, Futility oder Late Move Pruning, mildere Late Move Reductions, längere Erweiterungen. Spielt in Partien schwächer. |
| `Tactical Threads` | spin | 0 | 0–255 | Nur so viele Threads suchen wie im `Tactical Mode`, die anderen normal. Braucht `Threads` über 1: Der Hauptthread sucht immer normal, also wirken höchstens `Threads` − 1. Keine Wirkung mit `Tactical Mode`, der schon alle Threads erfasst. In Tests löste die normale Suche mehr Aufgaben, siehe [EPD-Testsuiten](https://github.com/silitho/SiCE/wiki/EPD-Testsuiten). |
| `Use LMR` | check | true | – | Late Move Reductions an/aus. |
| `Null Move Pruning` | check | true | – | Nullzug-Beschneidung an/aus (aus hilft bei Endspielanalysen mit viel Zugzwang). |
| `Reduction` | spin | 100 | 0–200 | Stärke der Late Move Reductions in Prozent (0 = keine, 200 = doppelt). |
| `Use MCTS` | check | false | – | Mit Monte-Carlo-Baumsuche statt Alpha-Beta suchen (siehe *Monte-Carlo-Baumsuche*). |
| `MCTS Explore` | spin | 4 | 0–1000 | Erkundung der Baumsuche in Hundertsteln (höher = breiter, niedriger = tiefer). |
| `MCTS Hash` | spin | 64 | 1–4096 MB | Speicher für den Suchbaum. |

Änderungen an `Hash` und `Threads` während einer Suche gelten ab der nächsten Suche.
