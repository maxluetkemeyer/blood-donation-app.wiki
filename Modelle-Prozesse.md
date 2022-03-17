# Prozessmodelle zur Blutspendeapp

In diesem Abschnitt soll es um die Prozesse der App gehen. Die Modelle dienen dazu, die Prozesse und insbesondere die Funktionalitäts der End User App zu erläutern und in vereinfachter, chronologischer Abfolge darzustellen.

# Inhaltsverzeichnis
- [Prozessmodelle zur Blutspendeapp](#prozessmodelle-zur-blutspendeapp)
- [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Gesamtfunktionalität](#1-gesamtfunktionalität)
  - [2. Buchungsprozess](#2-buchungsprozess)
  - [Weitere Modelle](#weitere-modelle)

___
## 1. Gesamtfunktionalität
Im Folgenden wird auf die Funktionalitätsweise der End User App eingegangen. Dabei wird sich am BPMN Modell orientiert. Genaue Beschreibungen zur Bedienung der App sind im Handbuch "Bedienungsanleitung App" zu finden.

<br>

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Process_Models/Gesamtfunktionalitaet1.png" alt="Gesamtfunktionalität-1">

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Process_Models/Gesamtfunktionalitaet2.png" alt="Gesamtfunktionalität-2">

<br>
Nach Starten der App wird ein Empfangs-Screen angezeigt der verschiedene interessante Informationen sowie dazu passende Bilder zeigt. Der User kann die einzelnen Elemente durchklicken und anschließend zum "Home-Screen" springen.
Vom "Home-Screen" aus kann zu anderen Seiten gewechselt werden. 
- Eine dieser Optionen ist, die Terminbuchung durchzuführen. Eine detaillierte Beschreibung ist unter 2. Buchungsprozesse zu finden. Sollte die Buchung beendet sein oder abgebrochen werden, gelangt der User zurück auf den Home-Screen. 
- Außerdem kann vom "Home-Screen" die Navigationsseite gestartet werden. Hier besteht die Option, mit einem Klick auf die Karte den Navigationsdienst des Endgerätes zu starten und die Routenberechnung durchzuführen. 
- Der FAQ Bereich kann geöffnet werden.
- Das Impressum kann geöffnet werden.
- Die Nutzerdaten können angezeigt werden. Hier können diese auch verändert werden.

## 2. Buchungsprozess
Der Buchungsprozess beginnt nach der Auswahl auf dem "Home-Screen" (siehe 1. Gesamtfunktionalität). Zur Orientierung dient das BPMN Modell (siehe PDF "Buchungsprozess").

<a href="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Process_Models/Buchungsprozess.pdf">Buchungsprozess</a>

<br>

- Sollte kein Geburtsdatum hinterlegt sein, wird der/die Nutzer:in nach ihrem Geburtsdatum gefragt.
- Wurde kein nach den Bestimmungen gültiges Geburtsdatum eingegeben, wird der Prozess abgebrochen. 
- Die freien Termine und aktuellen Fragen werden vom App-Server abgefragt. 
- Nutzer:in gibt das Wunschdatum ein. 
- Sollte ein, zu dem Zeitpunkt, ungültiges Datum (im Bereich der Zeitsperre) eingegeben worden sein, wird eine Überschreibung gefordert. 
- Nun kann die Wunschuhrzeit eingegeben werden. 
- Die Termindaten werden an den App-Server gesendet. 
- Hier wird geprüft, ob der Termin in der Zwischenzeit reserviert wurde.
  * Ja, er wurde reserviert. Rückgabe an die App und ein neuer Termin muss gewählt werden.
  * Nein, er ist noch frei. Termin wird im System als „reserviert“ hinterlegt. 
- Jetzt müssen die Fragen beantwortet werden.
  * Sollte eine unzulässige Antwort gegeben werden, wird die Buchung unterbunden.
  * Prozess wird weitergeführt. 
- Je nach tatsächlicher Implementierung werden folgend die weiteren persönlichen Daten eingegeben und die Buchung bestätigt. 
- Der Buchungsstatus wird an den App-Server übermittelt.
  * Buchung abgebrochen: Reservierung wird revidiert.
  * Buchung abgesendet: Termin an Mitarbeiter:in des Unternehmens übermitteln. 
0- Mitarbeiter:in entscheidet, ob der Termin angenommen werden soll.  
- Terminrückmeldung wird an die App übermittelt. 
- Endnutzer:in wird über die Rückmeldung informiert. 

Nach dem Absenden der Terminanfrage kann der User zum "Home-Screen" zurückkehren.

## Weitere Modelle

Um einen detaillierten Überblick zu weiteren relevanten Modellen zu erhalten wählen Sie einfach eine der folgenden Seiten aus:
  
- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Frontend">Frontendmodelle</a>

- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Backend">Backendmodelle</a>