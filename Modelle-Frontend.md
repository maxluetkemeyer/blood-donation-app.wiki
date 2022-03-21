# Frontend Modelle

Bei dem Frontend handelt es sich wie üblich um die sog. Präsentationsebene, d. h. um die Ebene und Elemente, welche unmittelbar für die Nutzer:innen sichtbar sind. Hierfür wird detaillierte auf die Konzeptmodelle für die einzelnen Funktionen der App eingegangen.

## Inhaltsverzeichnis

- [Frontend Modelle](#frontend-modelle)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [Konzeptmodelle Testen](#konzeptmodelle-testen)
    - [1. Onboarding](#1-onboarding)
    - [2. Navigation](#2-navigation)
    - [3 Buchungsprozess](#3-buchungsprozess)
    - [4. Karte](#4-karte)
    - [5. FAQ](#5-faq)
    - [6. Nutzerdaten](#6-nutzerdaten)
    - [7. Impressum](#7-impressum)
  - [Weitere Modelle](#weitere-modelle)


## Konzeptmodelle Testen

Um die Funktionalität und das Konzept der einzelnen Funktionalitäten der Blutspende App sicherzustellen, haben wir mehrere Integration-Tests in Flutter geschrieben, die die einzelnen Aspekte der App nachbilden.

Diese Tests wurden mithilfe der Packages „Test“, sowie „Flutter_Test“ und „Integration_Test“ von Flutter geschrieben. Die Nutzung der Packages bietet sich in unserem Fall an, da ein Großteil der App in Flutter geschrieben ist und diese Packages für die Durchführung von (Integration) Tests zugeschnitten sind. Damit die Tests übersichtlicher sind, wurden einzelne Schritte, wie die Auswahl eines bestimmten Buttons, als Workflows zusammengefasst.

Mit den Tests sollen reale und sinnvolle Aktionen von Nutzern in der App abgebildet werden und durch die Tests können wir sicherstellen, dass die Abläufe fehlerfrei möglich sind. Die Tests sind in einzelne Funktionalitäten gegliedert. Dabei stehen die Pfeile für die Aktionen von Usern und die Blöcke für die Anzeige, die aus der Interaktion folgt. Aufgrund der Dynamik der App war es bei einzelnen Aspekten nicht möglich, die Tests statisch zu schreiben. An der Stelle wurden die Tests manuell ausgeführt und sind nicht in der Testdatei implementiert. Im Folgenden werden die durchgeführten Tests genauer beschrieben.

### 1. Onboarding

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Onboarding.drawio.png" widgth=200>

Das Onboarding findet statt, wenn eine Nutzerin oder ein Nutzer die App zum ersten Mal startet. Dabei werden vier Informationsseiten angezeigt, wie zum Beispiel Informationen zu den Blutspenden am UKM. Ziel des Tests ist, die Verknüpfung zwischen den einzelnen Seiten und die Navigation über diese sicherzustellen. Wenn man das Onboarding vollständig durchlaufen hat, gelangt man zum Startbildschirm und der Test ist absolviert. Bei den weiteren Tests wird dieser Schritt durch die Funktion *init()* übersprungen.

### 2. Navigation

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Navigation.drawio.png" widgth=200>

Nach dem Onboarding kann mit der App interagiert werden. Dabei gibt es vier Hauptseiten, die über die Navigationsbar erreichbar sind: den Startbildschirm, die Buchungsübersicht, die Kartenübersicht und die FAQ Übersicht. Dieser Test stellt sicher, dass von jeder Übersicht in jede beliebige andere Übersicht gewechselt werden kann. Die Pfeile sind nach den Definitionen der Navigationsaktionen benannt.

### 3 Buchungsprozess

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Buchungsprozess.drawio.png" widgth=200>

Weil für das Testen des Buchungsprozesses mögliche Termine vorhanden sein müssen, handelt es sich bei dem Buchungsprozess um einen stark-dynamischen Prozess. Dieser wurde nicht implementiert, sondern manuell getestet.

Der Buchungsprozess ist der Kern der Blutspende-App. Dabei gibt es zwei Abfragen, die nicht von den Nutzer:innen durchgeführt werden: die vorhandenen Nutzerdaten und eine aktive Zeitsperre für das Blutspenden. Wenn der Buchungsprozess ohne vorhandene Nutzerdaten gestartet wird, muss zuerst der Namen und das Geburtsdatum der Nutzer:in eingeben werden. Damit alle Namen akzeptiert werden, gibt es fünf verschiedene Namen, die bei den Tests verwendet werden. Diese setzen sich aus Vor-, Zwischen- und Nachnamen, sowie Namen mit Sonderzeichen und Doppel-Namen zusammen. Weiterhin wird das Geschlecht und die Telefonnummer gefordert. Nachdem die Daten eingegeben wurden, kann der Tag für die Blutspende ausgewählt werden. Sollte der Tag wegen einer Zeitsperre ungültig sein, kann diese umgangen werden, oder es wird ein anderer Tag ausgewählt. Letztlich wird nach der präferierten Uhrzeit gefragt und es müssen alle Fragen, die eine Person vom Blutspenden ausschließen, beantwortet werden. Durch zwei weitere Bestätigungen wird der Termin gebucht und die Nutzer:innen befindet sich wieder auf der Startseite. Während des gesamten Prozesses, kann der Buchungsvorgang abgebrochen werden, wodurch man, nach einer Bestätigung, zurück zur Übersicht des Buchungsprozesses gelangt.

### 4. Karte

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Karte.drawio.png" widgth=200>

Die Übersicht der Karte wird getestet, indem einmal das angezeigte 360° Bild ausgewählt wird. Dazu wird noch die Anzeige der Karte, sowie die Verlinkung zu Google Maps getestet, wo der richtige Eingang zum Unternehmen bereits als Zielort eingetragen sein soll. 

### 5. FAQ

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Faq.drawio.png" widgth=200>

Bei den FAQ sollen die Nutzer:innen häufig gestellte Fragen angezeigt bekommen, falls etwas unklar ist oder sich ein generelles Bild geschaffen werden möchte. Dabei soll maximal eine Antwort für eine entsprechende Frage angezeigt werden. Dementsprechend wird durch das Ausklappen einer weiteren Antwort die bisher angezeigt geschlossen. Auch durch das erneute Auswählen der gleichen Frage wird die Antwort wieder eingeklappt. Da die einzelnen Fragen durch das Admin-Interface definiert werden, wurden auch diese Tests nur manuell durchgeführt.

### 6. Nutzerdaten

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/UserData.drawio.png" widgth=200>

Zu den Nutzerdaten gelangen die Nutzer:innen, indem das erweiterte Menu auswählt wird und dort die Nutzerdaten angeklickt werden. Auf der Seite werden der Name, das Geburtsdatum, das Geschlecht, die Telefonnummer, sowie der letzte Blutspendetermin angezeigt. Indem die Felder ausgewählt werden, können die gespeicherten Daten verändert werden. Wie auch schon bei dem Buchungsprozess werden dabei verschiedene Namen und Daten eingegeben, um auf die Funktionalität zu prüfen. So werden beispielsweise Angaben von Telefonnummern mit Slash oder einem Bindestrich getestet.

### 7. Impressum

<img src="https://raw.githubusercontent.com/maxluetkemeyer/blood-donation-app/main/documentation/images/Test_Models/Impressum.drawio.png" widgth=200>

Zuletzt wird auch die Impressums-Ansicht getestet. Diese kann über das gleiche Menu aufgerufen werden, wie die Nutzerdaten. Das Ziel ist, dass das Impressum vollständig und fehlerfrei angezeigt wird.

## Weitere Modelle

Um einen detaillierten Überblick zu weiteren relevanten Modellen zu erhalten, wählen Sie einfach eine der folgenden Seiten aus:

- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Prozesse">Prozessmodelle</a>

- <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Backend">Backendmodelle</a>