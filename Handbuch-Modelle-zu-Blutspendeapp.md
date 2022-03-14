//TODO: Modelle einsetzen

# Modelle zu Blutspendeapp
___

## Inhaltsverzeichnis

- [Modelle zu Blutspendeapp](#modelle-zu-blutspendeapp)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
- [1.  <a id="prozessmodelle">Prozessmodelle</a>](#1--prozessmodelle)
    - [1.1. App Modelle](#11-app-modelle)
      - [1.1.1. Gesamtfunktionalität](#111-gesamtfunktionalität)
      - [1.1.2. Buchungsprozess](#112-buchungsprozess)
    - [1.2. Backendmodelle](#12-backendmodelle)
      - [1.2.1. Terminkapazitätverwaltung](#121-terminkapazitätverwaltung)
      - [1.2.2. Buchungsbearbeitung](#122-buchungsbearbeitung)
      - [1.2.3. Fragenbearbeitung](#123-fragenbearbeitung)
- [2. <a id="datenmodelle">Datenmodelle</a>](#2-datenmodelle)
    - [2.1. FAQ](#21-faq)
    - [2.2. Sicherheitsfragen](#22-sicherheitsfragen)
    - [2.3. Termindaten](#23-termindaten)
- [3. <a id="konzeptmodelle">Konzeptmodelle</a>](#3-konzeptmodelle)
    - [3.1. Verbindungsmodell](#31-verbindungsmodell)
    - [3.2. Testmodelle](#32-testmodelle)
      - [3.2.1. Onboarding](#321-onboarding)
      - [3.2.2. Navigation](#322-navigation)
      - [3.2.3 Buchungsprozess](#323-buchungsprozess)
      - [3.2.4. Karte](#324-karte)
      - [3.2.5. FAQ](#325-faq)
      - [3.2.6. Nutzerdaten](#326-nutzerdaten)
      - [3.2.7. Impressum](#327-impressum)



---
# 1.  <a id="prozessmodelle">Prozessmodelle</a>
In diesem Abschnitt werden die einzelnen Prozesse erläutert und dargestellt.
### 1.1. App Modelle
#### 1.1.1. Gesamtfunktionalität
Im Folgenden wird auf die Funktionalitätsweise der End User App eingegangen. Dabei wird sich am BPMN Modell orientiert (siehe Abb. 1). Genaue Beschreibungen zur Bedienung der App sind im Handbuch "Bedienungsanleitung App" zu finden.<br>
***Bild einfügen***<br>
Nach Starten der App wird ein Empfangs-Screen angezeigt der verschiedene interessante Informationen sowie dazu passende Bilder zeigt. Der User kann die einzelnen Elemente durchklicken oder direkt zum "Home-Screen" springen.
Vom "Home-Screen" aus kann zu anderen Seiten gewechselt werden. 
- Eine dieser Optionen ist, die Terminbuchung durchzuführen. Hierzu ist unter 1.1.2. eine detaillierte Beschreibung zu finden. Sollte die Buchung beendet sein oder abgebrochen werden, gelangt der User zurück auf den Home-Screen. 
- Außerdem kann vom "Home-Screen" die Navigationsseite gestartet werden. Hier besteht die Option, mit einem Klick auf die Karte den Navigationsdienst des Endgerätes zu starten und die Routenberechnung durchzuführen. 
- Der FAQ Bereich kann geöffnet werden.
- Das Impressum kann geöffnet werden.
- Die Nutzerdaten können angezeigt werden. Hier können diese auch verändert werden.

#### 1.1.2. Buchungsprozess
Der Buchungsprozess beginnt nach der Auswahl auf dem "Home-Screen" (siehe 1.1.1.). Zur Orientierung dient das BPMN Modell (siehe Abb. 2).<br>
***Bild einfügen***<br>
- Sollte kein Geburtsdatum hinterlegt sein, wird der/die Nutzer:in nach ihrem Geburtsdatum gefragt.
- Wurde kein nach den Bestimmungen gültiges Geburtsdatum eingegeben, wird der Prozess abgebrochen. 
- Die freien Termine und aktuellen Fragen werden vom App-Server abgefragt. 
- Nutzer:in gibt Wunschdatum ein. 
- Sollte ein zu dem Zeitpunkt ungültiges Datum (im Bereich der Zeitsperre) eingegeben worden sein, wird eine Überschreibung gefordert. 
- Nun kann die Wunschuhrzeit eingegeben werden. 
- Die Termindaten werden an den App-Server gesendet. 
- Hier wird geprüft, ob der Termin in der Zwischenzeit reserviert wurde.  <br>
a. Ja, er wurde reserviert. Rückgabe an die App und ein neuer Termin muss gewählt werden. <br>
b. Nein, er ist noch frei. Termin wird im System als „reserviert“ hinterlegt. 
- Jetzt müssen die Fragen beantwortet werden. <br>
a. Sollte eine unzulässige Antwort gegeben werden, wird die Buchung unterbunden. <br>
b. Prozess wird weitergeführt. 
- Je nach tatsächlicher Implementierung werden jetzt die weiteren persönlichen Daten eingegeben und die Buchung bestätigt. 
- Der Buchungsstatus wird an den App-Server übermittelt. <br>
a. Buchung abgebrochen: Reservierung wird revidiert. <br>
b. Buchung abgesendet: Termin an Mitarbeiter:in des Unternehmens übermitteln. 
- Mitarbeiter:in entscheidet, ob der Termin angenommen werden soll.  
- Terminrückmeldung wird an die App übermittelt. 
- Endnutzer:in wird über die Rückmeldung informiert. 

Nach dem Absenden der Terminanfrage kann der User zum "Home-Screen" zurückkehren.

### 1.2. Backendmodelle

#### 1.2.1. Terminkapazitätverwaltung
Die Kapazität gibt an, wie viele maximale Termine für einen Zeitraum verfügbar sind. Sie kann in der Verwaltungsoberfläche in dem Fenster „Arbeitszeiten“ verändert werden. Die Terminplanung ist im Backend implementiert und freie Termine werden automatisch generiert oder gelöscht, wenn es eine Änderung bei den Kapazitäten gab. Grundsätzlich wird die definierte Anzahl an Terminen pro Viertelstunde erstellt. Dieser Zeitraum kann jedoch auch manuell, im Backend, abgeändert werden.
#### 1.2.2. Buchungsbearbeitung
Die Bearbeitung der Terminanfragen findet über die Verwaltungsoberfläche statt. Dort gibt es zwei Möglichkeiten, um Anfragen von Nutzern zu bearbeiten: Über die Anfragenmaske oder direkt über den Kalender.
-	In dem Anfragen-Fenster werden die angefragten Termine auf der linken Seite der Verwaltungsoberfläche angezeigt. Dort kann ein bestimmter Termin ausgewählt werden, wodurch mehr Daten über die Anfrage aufgelistet werden. So wird unter Anderem der Name, oder auch die Telefonnummer von Spendern angezeigt. Neben den Daten erscheinen auch Schaltflächen mit den Ausschriften „Bestätigen“ und „Ablehnen“. Durch einen Klick auf die entsprechende Schaltfläche wird die Anfrage entweder angenommen oder abgelehnt. Die Veränderung wird anschließend automatisch im Backend berücksichtigt und, durch die Verwendung des Websockets, an den Nutzer übermittelt.
-	Termine können auch über das Kalender-Fenster bearbeitet werden. Dort sind angefragte Termine gekennzeichnet und können einzeln ausgewählt werden. Bei den Informationen zu einem Termin wird ebenfalls der Status als „Ausstehend“ angezeigt. Dieser kann zu „Angenommen“ oder „Abgelehnt“ verändert werden, wodurch die Anfrage bearbeitet wurde. Auch in diesem Fall wird der Nutzer automatisch über das Backend benachrichtigt.<br>

Nachdem eine Terminanfrage angenommen wurde, muss sie eventuell noch in einen internen Kalender eingetragen werden.<br>
<br>
Aus der Sicht der Nutzer: Nachdem ein Nutzer eine Terminanfrage abgeschickt hat, wird diese als „Ausstehend“ angezeigt. Wenn die Anfrage über die Verwaltungsoberfläche bearbeitet wurde, erhält der Nutzer eine Benachrichtigung, ob der Termin angenommen oder abgelehnt wurde.

#### 1.2.3. Fragenbearbeitung
Die Fragen, die in den Frequently Asked Questions gelistet sind, sowie die Sicherheitsfragen, können über die Verwaltungsoberfläche verändert werden. Sie sind im Backend gespeichert und werden alle 15 Minuten aktualisiert.
Die Fragen können in der Verwaltungsoberfläche über das erweiternde Menu und dann unter Einstellungen gefunden werden. Wenn eine weitere Frage angelegt wird, muss sowohl die Fragestellung als auch die Antwort in den angebotenen Sprachen eingegeben werden. Grundsätzlich sind die Sprachen Englisch und Deutsch, diese können jedoch ebenfalls verändert werden.
Wenn es eine Änderung bei einer oder mehrerer der Fragen gab, aktualisiert das Backend, nach einer gewissen Zeit, alle Fragen. Diese werden daraufhin den Nutzern entweder bei den FAQ-Fragen, oder bei den Sicherheitsfragen angezeigt.

# 2. <a id="datenmodelle">Datenmodelle</a>
In diesem Abschnitt wird auf die Datenbankmodelle eingegangen. So werden die Datensätze des Backends dargestellt und auf die jeweiligen Merkmale eingegangen.
### 2.1. FAQ
***Bild Einfügen***<br>
Die FAQ (Freuquently Asked Questions) items können in mehreren Sprachen abgespeichert und angepasst werden. Dabei hat jede Frage eine ID und auch eine Position, an der sie am Ende zu sehen ist. Zu dieser Entität werden dann, abhängig davon wie viele Sprachen eingerichtet wurden, die passende Anzahl an Übersetzungsfragen erzeugt. Diese haben wieder eine ID. Natürlich beinhaltet diese Entität die Frage, in diesem Fall als "head" bezeichnet, und eine Antwort, der "body". Zudem wird die jeweilige Sprache abgespeichert.
### 2.2. Sicherheitsfragen
***Bild einfügen***<br>
Die Sicherheitsfragen, die im Buchungsprozess verwendet werden, verhalten sich ähnlich zu den FAQ items. Die einzelnen Fragen haben eine ID, eine Position und einen Indikator, ob die Eingabe "ja" richtig ist. Für die einzelnen Textelemente werden, wieder je nach Sprachauswahl entsprechende, Übersetzungsentität erstellt. Unterschied zu den FAQ Fragen ist: Der "head" enthält die Überschrift der Frage und der "body" enthält die spezifische Frage.
### 2.3. Termindaten
***Bild einfügen***<br>
Das Modell für die Termine beinhaltet drei Entitäten.<br>
<ul>
<li>Termin an sich</li>
<li>Die Buchungsanfrage</li>
<li>Die Person die den termin gebucht hat</li>
</ul>
Der Termin beinhaltet Attribute wie ID, den Startzeitpunkt und die Dauer. Zu einem Termin kann keine oder eine Buchungsanfrage zugeordnet werde. Eine Buchungsanfrage besteht aus einer ID, dem Zeitpunkt der Erstellung und dem aktuellen Status. Gleichermaßen kann einem Termin eine oder keine Person zugeordnet werden. Folgende Attribute sind für eine Person notwendig: <br>
<ul>
<li>ID</li>
<li>Name</li>
<li>Geburtsdatum</li>
<li>Geschlecht</li>
<li>Ob die Person schon Blut gespendet hat</li>
<li>Telefonnummer</li>
</ul>

# 3. <a id="konzeptmodelle">Konzeptmodelle</a>

### 3.1. Verbindungsmodell
***Darstellen wie Server mit Endgerät kommuniziert. Siehe z.B. Folie aus der Zwischenpräsentation***
Die Kommunikation der Anwendungssysteme wird via eine REST-API zur Datenbank ermöglicht. Die Verwaltungsoberfläche befindet sich dabei innerhalb der Unternehmensfirewall und eine Verbindung wird mit einem WebSocket hergestellt. Zugriffe auf die Datenbank von extern können nur über die App ermöglicht werden. Das Backend läuft in einem docker container und ist mit django designed.

### 3.2. Testmodelle
Um die Funktionalität der Blutspende App sicherzustellen, haben wir mehrere Integration Tests in Flutter geschrieben, die die einzelnen Aspekte der App nachbilden.<br>
Die Tests wurden mit Hilfe der Packages „Test“, sowie „Flutter_Test“ und „Integration_Test“ von Flutter geschrieben. Die Nutzung der Packager bietet sich in unserem Fall an, da ein Großteil der App in Flutter geschrieben ist und diese Packages für die Durchführung von (Integration) Tests zugeschnitten ist. Damit die Tests übersichtlicher sind wurden einzelne Schritte, wie die Auswahl eines bestimmten Buttons, als Workflows zusammengefasst.<br>
 Mit den Tests sollen reale und sinnvolle Aktionen von Nutzern in der App abgebildet werden und durch die Tests können wir sicherstellen, dass die Abläufe fehlerfrei möglich sind. Die Tests sind in einzelne Funktionalitäten gegliedert. Dabei stehen die Pfeile für die Aktionen von Usern und die Blöcke für die Anzeige, die aus der Interaktion folgt. Aufgrund der Dynamik der App war es bei einzelnen Aspekten nicht möglich, die Tests statisch zu schreiben. An der Stelle wurden die Tests manuell ausgeführt und sind nicht in der Testdatei implementiert. Im Folgenden werden die durchgeführten Tests genauer beschrieben.

#### 3.2.1. Onboarding
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Onboarding.drawio.png<br>
Das Onboarding findet statt, wenn ein Nutzer die App zum ersten Mal benutzt. Dabei werden ihm vier Informationsseiten angezeigt, wie zum Beispiel Informationen zu dem A-B-0 System bei den Blutgruppen. Ziel des Tests ist die Verknüpfung zwischen den einzelnen Seiten und die Navigation über diese sicherzustellen. Wenn man das Onboarding vollständig durchlaufen hat, gelangt man zum Startbildschirm und der Test ist absolviert. Bei den weiteren Tests wird dieser Schritt durch die Funktion init() übersprungen.

#### 3.2.2. Navigation
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Navigation.drawio.png
Nach dem Onboarding kann ein Nutzer mit der App interagieren. Dabei gibt es vier Hauptseiten, die über die Navigationsbar erreichbar sind: Den Startbildschirm, die Buchungsübersicht, die Kartenübersicht und die FAQ Übersicht. Dieser Test stellt sicher, dass ein Nutzer von jeder Übersicht in jede beliebige andere Übersicht wechseln kann. Die Pfeile sind nach den Definitionen der Navigationsaktionen benannt.

#### 3.2.3 Buchungsprozess
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Buchungsprozess.drawio.png<br>
Weil für das Testen des Buchungsprozesses mögliche Termine vorhanden sein müssen, handelt es sich bei dem Buchungsprozess um einen stark-dynamischen Prozess. Dieser wurde nicht implementiert, sondern manuell getestet.<br>
Der Buchungsprozess ist der Kern der Blutspende-App. Dabei gibt es zwei Abfragen, die nicht von dem Nutzer durchgeführt werden: Die vorhandenen Nutzerdaten und eine aktive Zeitsperre für das Blutspenden. Wenn der Buchungsprozess ohne vorhandene Nutzerdaten gestartet wird, muss ein Nutzer zuerst seinen Namen und sein Geburtsdatum eingeben. Damit alle Namen akzeptiert werden, gibt es fünf verschiedene Namen, die bei den Tests verwendet werden. Diese setzen sich aus Vor- Zwischen- und Nachnamen, sowie Namen mit Sonderzeichen und Doppel-Namen zusammen. Weiterhin werden Geburtsdatum und die Telefonnummer gefordert. Nachdem der Nutzer seine Daten eingegeben hat, kann er den Tag für die Blutspende auswählen. Sollte der Tag wegen einer Zeitsperre ungültig sein, kann diese umgangen werden, oder es wird ein anderer Tag ausgewählt. Letztlich wird der Nutzer nach der präferierten Uhrzeit gefragt und es müssen alle Fragen, die eine Person vom Blutspenden ausschließen, beantwortet werden. Durch zwei weitere Bestätigungen wird der Termin gebucht und der Nutzer befindet sich auf der Startseite. Während dem gesamten Prozess, kann ein Nutzer den Buchungsvorgang abbrechen, wodurch er, nach einer Bestätigung, bei der Übersicht zum Buchungsprozess landet.

#### 3.2.4. Karte
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Karte.drawio.png<br>
Die Übersicht der Karte wird getestet, indem einmal das angezeigte 360° Bild ausgewählt wird. Dazu wird noch die Anzeige der Karte, sowie die Verlinkung zu Google Maps getestet, wo der richtige Eingang zum Unternehmen bereits als Zielort eingetragen sein soll. 

#### 3.2.5. FAQ
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Faq.drawio.png<br>
Bei den FAQ soll ein Nutzer häufig gestellte Fragen angezeigt bekommen, falls er sich ebenfalls bei etwas unklar ist. Dabei soll maximal eine Antwort für eine entsprechende Frage angezeigt werden. Dementsprechend wird durch das Ausklappen einer weiteren Antwort die bisher angezeigt geschlossen. Auch durch das erneute Auswählen der gleichen Frage wird die Antwort wieder eingeklappt. Da die einzelnen Fragen durch das Admin-Interface definiert werden, wurden auch diese Tests nur manuell durchgeführt.

#### 3.2.6. Nutzerdaten
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/UserData.drawio.png<br>
Zu den Nutzerdaten gelangt ein Nutzer, indem er das erweiterte Menu auswählt und dort die Nutzerdaten anklickt. Auf der Seite werden der Name, das Geburtsdatum, das Geschlecht, die Telefonnummer, sowie der letzte Blutspendetermin angezeigt. Indem die Felder ausgewählt werden, können die gespeicherten Daten verändert werden. Wie auch schon bei dem Buchungsprozess werden dabei verschiedene Namen und Daten eingegeben, um auf die Funktionalität zu prüfen. So werden beispielsweise Angaben von Telefonnummern mit Slash oder einem Bindestrich getestet.

#### 3.2.7. Impressum
https://github.com/maxluetkemeyer/blood-donation-app/documentation/images/Test_Models/Impressum.drawio.png<br>
Zuletzt wird auch die Impressumsansicht getestet. Diese kann über das gleiche Menu aufgerufen werden, wie die Nutzerdaten. Das Ziel ist, dass das Impressum vollständig und fehlerfrei angezeigt wird.

