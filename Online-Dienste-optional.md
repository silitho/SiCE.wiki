<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Online-services-optional)

Nur in Builds mit `cmake -DSICE_ONLINE=ON` (braucht libcurl; der Standard-Build enthält keinen
Netzwerkcode und zeigt diese Optionen nicht). Alle drei Optionen sind standardmäßig aus; dann öffnet
SiCE nie eine Netzwerkverbindung.

- **Wann SiCE fragt:** nur für einen Partiezug (`go` mit Uhr oder `movetime`), nicht bei `go depth`,
  `nodes`, `mate`, `searchmoves`, `infinite` oder `ponder`, nicht mit `MultiPV` > 1, nicht in
  Chess960 und nicht mit weniger als 5 s auf der eigenen Uhr.
- **Reihenfolge:** lokales Buch, dann `OnlineSyzygy`, dann `OnlineBook`, dann die normale Suche.
- **`OnlineSyzygy`** fragt `tablebase.lichess.ovh` für Stellungen mit höchstens 7 Steinen, ohne
  Rochaderechte und mit mehr Steinen, als die lokalen Syzygy-Tabellen abdecken. SiCE spielt den
  besten Zug und meldet `info string online syzygy: <result> dtz <n>`.
- **`OnlineBook`** fragt chessdb.cn (`querybest`) bis zur Zugnummer `OnlineBookLimit` und meldet
  `info string online book: <move>`. Nach der ersten Stellung ohne Antwort fragt SiCE bis zum
  nächsten `ucinewgame` nicht mehr.
- **Fehler:** Jede Anfrage wartet höchstens 1 s. Bei einem Fehler, Zeitüberschreitung oder illegaler
  Antwort sucht SiCE normal; die Wartezeit geht von seiner Uhr ab. Anfragen werden einzeln gesendet;
  nach einer Antwort HTTP 429 (zu viele Anfragen) wird der Dienst 60 s nicht gefragt.
- **Testen:** Die Umgebungsvariablen `SICE_CHESSDB_URL` und `SICE_LICHESS_TB_URL` ersetzen die
  Adressen der Dienste, etwa durch einen lokalen Testserver.
- **Nutzungsbedingungen:** Lichess erlaubt die API-Nutzung in eigenen Programmen in vernünftigem
  Rahmen (eine Anfrage zur Zeit, eine Minute Pause nach HTTP 429). chessdb.cn veröffentlicht keine
  Bedingungen; bitte nutze den Dienst rücksichtsvoll.
