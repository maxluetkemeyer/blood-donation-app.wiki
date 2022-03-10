# Modelle zu Blutspendeapp
<ol type="1"> 
<li><a href="#prozessmodelle">Prozessmodelle</a></li>
<ol type="1">
<li>App Modelle</li>
<ol type="1">
<li>Gesamtfunktionalitäten</li>
<li>Buchungsprozess</li>
</ol>
<li>Backend Modelle</li>
<ol type ="1">
<li>Terminkapazitätverwaltung</li>
<li>Buchungsbearbeitung</li>
<li>Fragenbearbeitung</li>
</ol>
</ol>
<li><a href="#datenmodelle">Datenmodelle</a></li>
<ol type="1">
<li>FAQ</li>
<li>Sicherheitsfragen</li>
<li>Termindaten</li>
</ol>
<li><a href="#konzeptmodelle">Konzeptmodelle</a></li>
<ol type="1">
<li>Verbindunsmodell/Distributionsmodell</li>
<li>Testmodelle</li>
</ol>
</ol>
</ol>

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
b. Buchung abgesendet: Termin an Mitarbeiter:in des UKM übermitteln. 
- Mitarbeiter:in entscheidet, ob der Termin angenommen werden soll. 
- Wenn der Termin angenommen wird, muss der Termin in das LIS eingetragen werden. 
- Terminrückmeldung wird an die App übermittelt. 
- Endnutzer:in wird über die Rückmeldung informiert. 

Nach dem Absenden der Terminanfrage kann der User zum "Home-Screen" zurückkehren.

### 1.2. Backendmodelle

#### 1.2.1. Terminkapazitätverwaltung
***Hier darstellen was passiert wenn man die Kapazität im "Planner" verändert***
#### 1.2.2. Buchungsbearbeitung
***Hier Prozess beschreiben wie die Bearbeitung von Terminanfragen verläuft***
#### 1.2.3. Fragenbearbeitung
***Hier Prozess der FAQ/Sicherheitsfragen-Bearbeitung erläutern***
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

### 3.1. Verbindungsmodell/Distributionsmodell
***Darstellen wie Server mit Endgerät kommuniziert. Siehe z.B. Folie aus der Zwischenpräsentation***

### 3.2. Testmodelle
***Welche Methoden haben wir zum Testen verwendet? <br>
Warum haben wir diese verwendet?<br>
Welche Fälle decken wir damit ab?<br>
Welche Fälle decken wir nicht damit ab?***

