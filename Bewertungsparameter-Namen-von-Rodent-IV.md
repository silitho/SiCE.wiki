<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Startseite](https://github.com/silitho/SiCE/wiki/Startseite) · [English](https://github.com/silitho/SiCE/wiki/Evaluation-parameters-Rodent-IV-names)

Neben den Optionen oben listet `uci` die Bewertungsparameter von Rodent IV unter ihren
ursprünglichen Namen. Die Standardwerte sind die Werte von Rodent nach Texel-Tuning an
Selbstspielpartien von SiCE (Version 0.3.23) und einer Anpassung an Bewertungen von Stockfish
(Version 0.3.68). Sie lassen sich mit `setoption` und durch Persönlichkeitsprofile setzen. Bei den
Namen ist Groß- und Kleinschreibung egal.

| Gruppe | Optionen |
| :-- | :-- |
| Figurenwerte | `PawnValueMg`, `PawnValueEg`, `KnightValueMg`, `KnightValueEg`, `BishopValueMg`, `BishopValueEg`, `RookValueMg`, `RookValueEg`, `QueenValueMg`, `QueenValueEg` (Standard 71/120, 501/383, 503/410, 456/705, 1058/1130) |
| Materialkorrekturen | `BishopPairMg`, `BishopPairEg`, `KnightPair`, `RookPair`, `MinorVsQueen`, `ExchangeImbalance`, `KnightLikesClosed`, `RookLikesOpen`, `Material` (Gewicht in %) |
| Figuren behalten (nur eigene Seite) | `KeepPawn`, `KeepKnight`, `KeepBishop`, `KeepRook`, `KeepQueen` |
| Figuren-Feld-Tabellen | `PrimaryPstStyle`, `SecondaryPstStyle` (0–4), `PrimaryPstWeight`, `SecondaryPstWeight` |
| Königssicherheit und Beweglichkeit | `OwnAttack`, `OppAttack`, `OwnMobility`, `OppMobility`, `FlatMobility`, `KingTropism`, `PawnShield`, `PawnStorm`, `PawnChains` |
| Bauern | `DoubledPawnMg`, `DoubledPawnEg`, `IsolatedPawnMg`, `IsolatedPawnEg`, `IsolatedOnOpenMg`, `BackwardPawnMg`, `BackwardPawnEg`, `BackwardOnOpenMg`, `PawnMass`, `PassedPawns` |
| Drohungen und Raum | `PiecePressure` (hängende und angegriffene Figuren, nur der von Rodent übernommene Teil), `Space` (zentrale Felder, Standard 0) |
| Figuren und Muster | `Lines` (Türme auf offenen Linien und der 7. Reihe), `Outposts`, `FianchBase`, `FianchKing`, `ReturningB`, `blockedcpawn` |
| Gespeichert, ohne Wirkung | `PawnStructure` (auch in Rodent IV unbenutzt) |

`Dynamism` ist ein einzelner Stilregler nach dem Vorbild von Komodo und kein Rodent-Parameter. Er
skaliert vier Terme der Bewertung gemeinsam: Beweglichkeit, Königssicherheit, Drohungen und Raum.
Material, Figuren-Feld-Tabellen, Bauernstruktur, Freibauern und Endspielwissen behalten ihr Gewicht.
100 lässt die Bewertung unverändert, 200 verdoppelt diese Terme und 0 schaltet sie ab. Er wirkt
zusätzlich zu den Gewichten in der Tabelle und kann so auch ein Profil schärfer oder ruhiger machen;
setze ihn nach dem Laden des Profils, denn das Laden stellt ihn auf 100 zurück, sofern das Profil
keine eigene Zeile `Dynamism` enthält. `eval` zeigt die skalierten Werte. Der Standardwert ist
getunt; andere Werte sind für den Stil gedacht, nicht für die Stärke.

„Own“ und „Opp“ beziehen sich auf die Seite, die SiCE spielt (die Seite am Zug beim Start der Suche;
bei `eval` die Seite am Zug). Die Kurzformen `PawnValue`, `KnightValue`, `BishopValue`, `RookValue`
und `QueenValue` setzen den Mg- und den Eg-Wert zugleich; sie werden angenommen, aber nicht
aufgelistet. Die internen Rodent-Namen (zum Beispiel `N_ATT1`, `PMG5`, `P_SH_2`) werden zum Tunen
ebenfalls angenommen.

## Der Befehl `eval`

`eval` gibt je Term eine Zeile mit dem Mittelspielwert (Mg), dem Endspielwert (Eg) und dem nach
Partiephase gemischten Wert aus, dann die Summe, die Phase (24 = alle Figuren auf dem Brett,
0 = Bauernendspiel), die benutzten Figurenwerte und die Bewertung aus Sicht von Weiß und aus Sicht
der Seite am Zug. Alle Termwerte sind aus Sicht von Weiß. Mit `EvalBlur` (oder begrenzter Stärke)
zeigt eine zusätzliche Zeile `EvalBlur offset: <n>` das in den beiden Bewertungen enthaltene
Rauschen. In remisträchtigen Endspielen (ungleichfarbige Läufer, Turmendspiele ohne Bauern, falscher
Läufer und Ähnliches) wird die Summe der Terme verkleinert; eine Zeile `Draw scale: <n>/64` vor der
Summe zeigt den Faktor. Die Zeile `Complexity` korrigiert den Endspielwert danach, wie gut die
Stellung zu gewinnen ist: viele Bauern, Freibauern, Bauern auf beiden Flügeln, vorgerückte oder
entfernte Könige erhöhen den Endspielwert der stärkeren Seite; eine bauernlose oder blockierte
Stellung senkt ihn. Die Korrektur ändert nie das Vorzeichen des Endspielwerts.

In Turmendspielen (nur Könige, Bauern und ein oder zwei Türme je Seite) bewertet die Zeile
`Passed pawns` auch, wie nah beide Könige am Umwandlungsfeld eines Freibauern stehen, ob der
Freibauer einen Bauern auf einer Nachbarlinie hat, dass Randbauern weniger wert sind, und vom König
angegriffene gegnerische Bauern.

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

## Der Befehl `explain`

`explain` fasst dieselbe Bewertung in Worte. Es sagt, wer besser steht, dann, welche Terme den
Unterschied ausmachen, die schwersten zuerst, und zuletzt die schlechteste Figur jeder Seite:

```
fen r2qr1k1/pp1n1pp1/2p2n1p/3pN3/1b1P4/2NBP3/PPQ2PPP/R4RK1 w - - 0 13
explain
White is clearly better (+1.72 without a search).
A short search sees it differently: White is slightly better (+0.37).
Black's king on g8 is less safe: two white pieces attack the squares around it (+0.91).
White's pieces and pawns stand on better squares (+0.39).
White's pieces are more mobile: 26 safe squares against 22 (+0.19).
```

- Die Werte sind in Bauerneinheiten aus Sicht von Weiß: `+` ist gut für Weiß, `-` für Schwarz.
- Die erste Zeile und die Gründe kommen allein aus der Bewertung. Sie irrt, wenn eine Figur hängt
  oder ein Abtausch halb fertig ist. Daher prüft eine kurze Suche das Urteil, und eine zweite Zeile
  folgt, wenn sie ein Matt findet oder zu einem deutlich anderen Ergebnis kommt:

  ```
  explain
  White has a decisive advantage (+4.27 without a search).
  A short search sees it differently: Black is slightly better (-0.66).
  ```

- Nimm `hint` für den besten Zug und `threat` für das, was der Gegner vorhat.
- Terme unter 0,15 Bauern werden weggelassen. Die Einzelheiten nach dem Doppelpunkt (schwache Bauern,
  Freibauern, angegriffene Figuren, offene Linien) kommen vom Brett; es sind höchstens drei je Satz.
- Ein sicheres Feld ist eines, das die Figur angreift, das keine eigene Figur besetzt und kein
  gegnerischer Bauer angreift. Die schlechteste Figur ist der Springer, Läufer, Turm oder die Dame
  mit dem niedrigsten Wert für Feld und Beweglichkeit. Sie wird nur genannt, wenn dieser Wert klar
  negativ ist.
- In remisträchtigen Endspielen sagt eine Zeile, wie viel vom Vorteil zählt, wie `Draw scale` in
  `eval`.
- Ist die Partie vorbei, wird nur das Ergebnis gezeigt. Um zwei Züge zu vergleichen, nimm
  `why <move>`.

## Erklärungen auf Deutsch

Mit der Option `Language` auf `German` antworten `explain`, `why` und `hint` (auch `hint 1` bis
`hint 3`) auf Deutsch:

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

- Um die Einstellung zu behalten, schreibe `Language = German` in `sice.ini`. Für einen einzelnen
  Aufruf nimm `sice --option Language=German explain "<FEN>"`.
- Aussagen, Zahlen und Züge sind in beiden Sprachen gleich. Züge behalten die englischen
  Figurenbuchstaben (`Nf3`), weil SiCE sie auch so liest.
- Alle anderen Ausgaben bleiben englisch, zum Beispiel `eval`, `threat`, `train` und `annotate`.
