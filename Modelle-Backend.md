# Modelle zum Backend der Blutspende-App

Das Backend ist das Gegenstück zum Frontend. Anders als beim Frontend hat das Backend weniger den Bezug zu den Nutzer:innen als viel mehr die Nähe zum System. Primär beschäftigt sich das Backend mit der Datenverarbeitung und -speicherung im Hintergrund unserer Blutspende-App.

In dem Abschnitt zum Backend sollen vor allem das Verbindungsmodell der App thematisiert werden, welches die Abhängigkeiten einzelnen Layer der App erläutert. Des Weiteren werden sowohl die Datenmodelle (speziell das der FAQs, der Sicherheitsfragen und der Termindaten) und die Verwaltung der Terminkapazitäten, sowie die Buchungs- und Fragebearbeitung erläutert und mittels Modellen näher gebracht.

# Inhaltsverzeichnis

- [Modelle zum Backend der Blutspende-App](#modelle-zum-backend-der-blutspendeapp)
- [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [Verbindungsmodell](#verbindungsmodell)
  - [Datenmodelle](#datenmodelle)
    - [1. FAQ](#1-faq)
    - [2. Sicherheitsfragen](#2-sicherheitsfragen)
    - [3. Termindaten](#3-termindaten)
  - [Terminkapazitätsverwaltung](#terminkapazitätsverwaltung)
  - [Buchungsbearbeitung](#buchungsbearbeitung)
  - [Fragebearbeitung](#fragebearbeitung)
  - [Weitere Modelle](#weitere-modelle)


## Verbindungsmodell

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/Netzwerkarchitektur.png" alt="Netzwerkarchitektur-App" width=800>

<br>
<br>

Die Kommunikation der Anwendungssysteme wird via REST-API zur Datenbank ermöglicht. Die Verwaltungsoberfläche befindet sich dabei innerhalb der Unternehmensfirewall und eine Verbindung wird mit einem Web Socket hergestellt. Externe Zugriffe auf die Datenbank können nur über die App ermöglicht werden. Das Backend läuft in einem Docker-Container und ist mit Django designt.

## Datenmodelle

Das hier abgebildete Modell stellt das Datenmodell für die Termine dar. Im Folgenden wird immer mal wieder auf dieses Gesamtmodell hingewiesen.

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/Datenmodell.png" alt="Datenmodell" width=800>

<br>

### 1. FAQ

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/FAQ.png" alt="FAQ" width=800>

<br>
<br>

Die FAQ (Freuquently Asked Questions) Items können in mehreren Sprachen abgespeichert und angepasst werden. Dabei hat jede Frage eine ID und auch eine Position, an der sie am Ende zu sehen ist. Zu dieser Entität werden dann, abhängig davon wie viele Sprachen eingerichtet wurden, die passende Anzahl an Übersetzungsfragen erzeugt. Diese haben wieder eine ID. Natürlich beinhaltet diese Entität die Frage, in diesem Fall als "head" bezeichnet, und eine Antwort, der "body". Zudem wird die jeweilige Sprache abgespeichert.

### 2. Sicherheitsfragen

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/Sicherheits-und-Spenderfragen.png" alt="Sicherheits- und Spenderfragen" width=800>

<br>
<br>

Die Sicherheitsfragen, die im Buchungsprozess verwendet werden, verhalten sich ähnlich zu den FAQ items. Die einzelnen Fragen haben eine ID, eine Position und einen Indikator, ob die Eingabe "ja" richtig ist. Für die einzelnen Textelemente werden, wieder je nach Sprachauswahl entsprechende, Übersetzungsentität erstellt. Unterschied zu den FAQ Fragen ist: Der "head" enthält die Überschrift der Frage und der "body" enthält die spezifische Frage.

### 3. Termindaten

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/Terminbuchung.png" alt="Terminbuchung" width=800>

<br>
<br>

Das Modell für die Termine beinhaltet drei Entitäten.

<ul>
<li>Termin an sich</li>
<li>Die Buchungsanfrage</li>
<li>Die Person, die den Termin gebucht hat</li>
</ul>
Der Termin beinhaltet Attribute wie ID, den Startzeitpunkt und die Dauer. Zu einem Termin kann keine oder eine Buchungsanfrage zugeordnet werde. Eine Buchungsanfrage besteht aus einer ID, dem Zeitpunkt der Erstellung und dem aktuellen Status. Gleichermaßen kann einem Termin eine oder keine Person zugeordnet werden (vgl. Datenmodell). Folgende Attribute sind für eine Person notwendig: <br>
<ul>
<li>ID</li>
<li>Name</li>
<li>Geburtsdatum</li>
<li>Geschlecht</li>
<li>Ob die Person schon Blut gespendet hat</li>
<li>Telefonnummer</li>
</ul>

## Terminkapazitätsverwaltung

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/documentation/documentation/images/Backend_Models/Kapazitaeten.png" alt="Kapazitäten" width=800>

<br>
<br>
Die Kapazität gibt an, wie viele maximale Termine für einen Zeitraum verfügbar sind. Sie kann in der Verwaltungsoberfläche in dem Fenster „Arbeitszeiten“ verändert werden. Die Terminplanung ist im Backend implementiert und freie Termine werden automatisch generiert oder gelöscht, wenn es eine Änderung bei den Kapazitäten gab. Grundsätzlich wird die definierte Anzahl an Terminen pro Viertelstunde erstellt. Dieser Zeitraum kann jedoch auch manuell, im Backend, abgeändert werden.

## Buchungsbearbeitung

Die Bearbeitung der Terminanfragen findet über die Verwaltungsoberfläche statt. Dort gibt es zwei Möglichkeiten, um Anfragen von Nutzer:innen zu bearbeiten: über die Anfragemaske oder direkt über den Kalender.

-	In dem Anfragen-Fenster werden die angefragten Termine auf der linken Seite der Verwaltungsoberfläche angezeigt. Dort kann ein bestimmter Termin ausgewählt werden, wodurch mehr Daten über die Anfrage aufgelistet werden. So wird unter anderem der Name, oder auch die Telefonnummer von Spender:innen angezeigt. Neben den Daten erscheinen auch Schaltflächen mit den Aufschriften „Bestätigen“ und „Ablehnen“. Durch einen Klick auf die entsprechende Schaltfläche wird die Anfrage entweder angenommen oder abgelehnt. Die Veränderung wird anschließend automatisch im Backend berücksichtigt und, durch die Verwendung des Websockets, an die Nutzer:innen übermittelt.
-	Termine können auch über das Kalender-Fenster bearbeitet werden. Dort sind angefragte Termine gekennzeichnet und können einzeln ausgewählt werden. Bei den Informationen zu einem Termin wird ebenfalls der Status als „Ausstehend“ angezeigt. Dieser kann zu „Angenommen“ oder „Abgelehnt“ verändert werden, wodurch die Anfrage bearbeitet wurde. Auch in diesem Fall werden die Nutzer:innen automatisch über das Backend benachrichtigt.

Nachdem eine Terminanfrage angenommen wurde, muss sie eventuell noch in einen internen Kalender eingetragen werden.

Aus der Sicht der Nutzer:innen: Nachdem eine Terminanfrage abgeschickt wurde, wird diese als „Ausstehend“ angezeigt. Wenn die Anfrage über die Verwaltungsoberfläche bearbeitet wurde, erhalten die Nutzer:innen eine Benachrichtigung, ob der Termin angenommen oder abgelehnt wurde.

## Fragebearbeitung

Die Fragen, die in den Frequently Asked Questions gelistet sind, sowie die Sicherheitsfragen, können über die Verwaltungsoberfläche verändert werden. Sie sind im Backend gespeichert und werden alle 15 Minuten aktualisiert.
Die Fragen können in der Verwaltungsoberfläche über das erweiternde Menu und dann unter Einstellungen gefunden werden. Wenn eine weitere Frage angelegt wird, muss sowohl die Fragestellung als auch die Antwort in den angebotenen Sprachen eingegeben werden. Grundsätzlich sind die Sprachen Englisch und Deutsch, diese können jedoch ebenfalls verändert und angepasst werden.
Wenn es eine Änderung bei einer oder mehrerer der Fragen gab, aktualisiert das Backend, nach einer gewissen Zeit, alle Fragen. Diese werden daraufhin den Nutzer:innen entweder bei den FAQ-Fragen, oder bei den Sicherheitsfragen angezeigt.

## Weitere Modelle

Um einen detaillierten Überblick zu weiteren relevanten Modellen zu erhalten, wählen Sie einfach eine der folgenden Seiten aus:

- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Prozesse">Prozessmodelle</a>
  
- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Frontend">Frontendmodelle</a>
