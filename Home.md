Welcome to the anagrammerator wiki!

Anforderungen, Wünsche, Ideen
=============================

Hier kann jede und jeder seine Wünsche für den Anagrammerator V2 anhängen. 

## Rahmenbedingungen

- Suche mit mehr als zwei Blankos --> NEIN, nur was im Rahmen der Spielregeln möglich wäre.
- Suche mit 15 oder mehr Buchstaben --> NEIN, mehr als 15 ist sinnlos, da die Worte nur 15 Buchstaben lang sind, 
und ein 15-buchstabiges Wort kann nicht platziert werden.

## Geplante Features
- Suche nach gültigen deutschen Anagrammen, die nach SCRABBLE-Regeln gelegt werden dürfen.
- Bis zu zwei Blankos
- Bis zu 12 anderen Buchstaben
- Mustersuche: 
  - * = Platzhalter für eine unbekannte Anzahl von beliebigen Buchstaben 
  - ? = Platzhalter für genau einen beliebigen Buchstaben 
  - Kleine Buchstaben stehen symbolisch für die eigenen Buchstaben auf der Bank
  - Grosse Buchstaben stehen symbolisch für bereits gelegte Buchstaben auf dem Brett
- Sortierung: 
  - Nach Wortlänge

--> Beispiele für Mustersuche anfügen

### Aktualisierung

Um die Liste der gültigen Worte aktuell zu halten, braucht es menschliche Interaktion. 
Es muss eine Möglichkeit geschaffen werden, ungültige Worte aus dem Verkehr zu ziehen, 
und neu zugelassene einzufügen. 

Hinzufügen wird momentan mit einem Eingabe-Feld gelöst, dass in den offiziellen Scrabble-Checkern überprüft,
ob das Wort wirklich gültig ist und dann aufnimmt. 

Das Entfernen wird dadurch gelöst, das ein Benutzer ein Wort "Anzweifeln" kann, 
was dann auch den Check auslöst. 

Dies ist keine optimale Lösung, aus den folgenden, teils brand-aktuellen Gründen:

- Wenn die Checkers nicht online sind, kann ein Wort nicht überprüft werden.
- Die Wortliste wird optimalerweise einmaling in eine sogenannte Trie-Struktur überführt, 
  weil es eine Weile dauert, dafür nachher sehr schnell Resultate liefert.
  Bei jeder Änderung der Liste müsste die Struktur neu erstellt werden, oder andere Hacks gefunden werden. (<- Im Einsatz!)

## Mögliche Erweiterungen
- Sortierung nach Wortsumme
- Sortierung unter Berücksichtigung der Blankos (wie genau?)

Lasst Eurer Vorstellungskraft freien Lauf!