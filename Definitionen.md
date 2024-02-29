# Webapp
## Naming:
- Generell alles auf Deutsch
### Erlebnis:
-	Ein „Event“ das erstellt werden kann 
-	Ein „miteinander“
### Besucher:
-	Wenn nicht eingeloggt oder registriert
-	Soll öffentliche Events (eingeschränkt) einsehen können
### Nutzer / Person (abstrakte Klasse?):
-	Für Veranstalter, Teilnehmer, Interessent ?
### Veranstalter:
-	Ersteller eines Erlebnis
-	Vormals „Creator“
### Teilnehmer:
-	Vormals „Consumer“
-	Sobald ich mich auf ein Erlebnis anmelde -> Teilnehmer
-	Möglichkeit zur Abmeldung -> kein Teilnehmer mehr
### Interessent:
-	Vormals „Consumer“
-	Frage: Herz-Button oder Stern-Button („merken“) -> Interessent? Oder per Default Interessent wenn ich mich noch nicht zu einem Erlebnis angemeldet habe?

## Offene Fragen:
#### Fragen über Bezahlung?:
-	Veranstalter darf nichts damit Verdienen
-	Materialkosten: beim erstellen einer Erlebnis angeben, Bar bei Erlebnis mitbringen (Figma –> „Mitbringen“)
-	Abklären Möglichkeit auf Förderungen?
## Eventstorming:
### Fragezeichen bei Eventstorming
#### Ansicht Eingeloggt vs. ausgeloggt: 
-	Erlebnisinfos: Titel, Beschreibung, Ort, Zeit, Bild (ausgeloggt)
-	Erlebnisinfos: Titel, Beschreibung, Ort, Zeit, Bild, Adresse, Veranstalterinfos? (eingeloggt)
####  Erlebnis:
-	Frage: ein Erlebnis - ein Termin (1:1?) oder ? -> Datenmodell  Coaching
-	Mehrtägig = von… bis…
#### Termin:
-	Termin muss bei Erstellung des Erlebnis fixiert werden
#### Benachrichtigung:
-	Können vom Nutzer eingestellt werden
-	Z.B.: Bei Änderung der Erlebnisinfos, private Nachricht erhalten, Erlebnis verschoben, abgesagt
#### Nachricht :
-	Innerhalb der Plattform
-	(nur) Teilnehmer können private Nachrichten an Veranstalter senden
-	Veranstalter kann Nachrichten an alle und/oder einzelne Teilnehmer senden

#### Einschränkung der Teilnehmer:
-	Coaching!
#### Tags:
-	Nutzer gibt Interessens-Tags bei Erstellung des Profils an; können geändert werden.
-	Anhand dieser Tags wird vorgefilter
-	Liste an vorgefertigten Tags
-	Option neue Tagvorschläge senden


27.02.2024 - neues Naming
Teilnehmer  auf ein Erlebnis angemeldeter User
Veranstalter  Erlebnisersteller
Interessent  Der wo’s Herzle klickt hot (auf ein Erlebnis)
Besucher  schaut sich die öffentlichen Events an
Nutzer  übergeordnete Bezeichnung für jemanden der auf der Plattform registriert ist 
Nebenbedingung:
•	Ein Nutzer kann niemals gleichzeitig auch Besucher sein