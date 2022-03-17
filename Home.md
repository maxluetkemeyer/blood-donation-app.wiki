# Willkommen im Wiki der Blutspende-App!

//TODO: Wer sind wir, was haben wir gemacht, link zu Blog und WWU

//Motivation (Telefon UKM)

//Projektseminar mit MS-Hack

//Struktur der Dokumentation

//TODO: Reihenfolge der Inhalte anpassen, erst Installation, dann Anpassung, dann Handbücher, etc.
//eventuell Sortieren in Backend und Frontend...

//TODO: Als Text und nicht als Liste. nach dem Motto:

```markdown
## Anpassung | Erste Konfiguration App

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/App-Kofiguration">Hier</a> können sie...

## Benutzeranleitung Admininterface

...
```

## Inhaltsverzeichnis

- [Willkommen im Wiki der Blutspende-App](#willkommen-im-wiki-der-blutspende-app)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Projektseminar: Hack Münster - Make Münster jovel!](#1-projektseminar-hack-münster---make-münster-jovel)
    - [1.1. Motivation](#11-motivation)
    - [1.2. Projektseminar und MÜNSTERHACK](#12-projektseminar-und-münsterhack)
    - [1.3. Struktur der Dokumentation](#13-struktur-der-dokumentation)
  - [2. Inhalte der Dokumentation](#2-inhalte-der-dokumentation)
    - [2.1. Allgemein](#21-allgemein)
    - [2.2. Frontend](#22-frontend)
      - [2.2.1. App](#221-app)
      - [2.2.2. Verwaltungsoberfläche](#222-verwaltungsoberfläche)
    - [2.3. Backend](#23-backend)

## 1. Projektseminar: Hack Münster - Make Münster jovel!

### 1.1. Motivation

Dieses Projekt ist im Rahmen des Projektseminars „Hack Münster - Make Münster jovel!“ an der Westfälische Wilhelms-Universität Münster im Wintersemester 2021/2022 in Kooperation mit dem [Universitätsklinikum Münster](https://www.ukm.de/) und der [UKM Blutspende](https://ukm-blutspende.de/) entstanden.

Unsere zwei Betreuer:innen, Armin und Nina, hatten sich für das Projektseminar des [Wirtschaftsinformatik-Bachelors](https://www.wi.uni-muenster.de/de/studieninteressierte/unsere-studiengaenge/bachelor) ein besonderes Konzept überlegt – die Studierenden sollten sich ihr Projekt selbst aussuchen und damit am MÜNSTERHACK teilnehmen. 

>[Beim MÜNSTERHACK kommt die Tech-Szene in Münster zusammen und entwickelt gemeinsam Ideen und Prototypen, um die eigene Stadt noch lebenswerter zu machen.](https://www.muensterhack.de/) 

Nach vielen Stunden Brainstorming ist uns die Idee einer Blutspende-App für das [Universitätsklinikum Münster](https://www.ukm.de/) gekommen. 

In der [UKM Blutspende](https://ukm-blutspende.de/) werden Termine für die Vollblut-, Thrombozyten- und Blutplasma-Spende noch per Telefon vereinbart.
Diesen Prozess der Terminvergabe wollten wir Studierenden digitalisieren und vereinfachen - um nicht nur die Mitarbeiter:innen der UKM Blutspende zu entlasten sondern auch die Blutspendebereitschaft der Münsteraner:innen zu erhöhen.


### 1.2. Projektseminar und MÜNSTERHACK

Am 24. und 25. September 2021 haben wir Studierenden mit der Idee einer Blutspende-App für die [UKM Blutspende](https://ukm-blutspende.de/) am MÜNSTERHACK teilgenommen.

Nach der Einführung und den Ideenpitches hatten wir 30 Stunden Zeit um einen Prototypen der App zu erstellen und einen Abschlusspitch vorzubereiten. 

Mit dem ersten Prototypen der Blutspende-App und dem [Abschlusspitch](https://youtu.be/1DDFkV7o2Fw?t=4837) haben wir den 2. Preis des Publikums, den 3. Platz der Jury und ein Preisgeld von 250€ gewonnen.  

In den folgenden sechs Monaten haben wir die [App](https://github.com/maxluetkemeyer/blood-donation-app/wiki#22-frontend), ihre Funktionen und ihr Design überarbeitet. 

Um Inhalte der App bearbeiten und Termine erstellen zu können, wurde zusätzlich eine [Verwaltungsoberfläche](https://github.com/maxluetkemeyer/blood-donation-app/wiki#22-frontend) programmiert.
In der Verwaltungsoberfläche finden Sie ein Dashboard, einen Kalender, alle  Terminanfragen, einen Planer und Bearbeitungsfunktionen für die FAQs und die Spendetauglichkeitsfragen.  

//TODO: Links zu https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-Verwaltungsoberfl%C3%A4che wenn fertig

Das [Backend](https://github.com/maxluetkemeyer/blood-donation-app/wiki#23-backend) beinhaltet Funktionen zur Datenverarbeitung und -speicherung und stellt die Schnittstelle zum Datenbank-Server/Dateizugriffssystem dar. Damit die Blutspende-App und die Verwaltungsoberfläche uneingeschränkt funktionieren, ist die korrekte Einrichtung des Backends essenziell.

Um die Entwicklung der Anwendungen so transparent wie möglich zu gestalten haben wir in den sechs Monaten des Projekts zusätzlich einen 
[Blog](https://hack-muenster.uni-muenster.de/) geführt. Dort haben wir versucht so viele Einblicke wie möglich in unser Projekt und das Projektseminar zu geben. //TODO: Link ändern wenn Blog verstatischt ist

### 1.3. Struktur der Dokumentation

In der Dokumentation des Repositorys finden Sie alle Informationen, welche Sie benötigen um die App, die Verwaltungsoberfläche und das Backend zu verstehen und an Ihre Ansprüche und/oder Verwendungszwecke anzupassen. 

Zusätzlich finden Sie Installations- und Benutzeranleitungen zur App, der Verwaltungsoberfläche und dem Backend.

Außerdem beinhaltet die Dokumentation Prozess-, Daten- und Konzept-Modelle und Informationen zu verwendeten Frameworks in der App, der Verwaltungsoberfläche und dem Backend. 

## 2. Inhalte der Dokumentation

### 2.1. Allgemein

#### Um einen möglichst schlüssigen Überblick über das gesamte Projekt zu erhalten, empfehlen wir die folgende Reihenfolge an Texten:

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Rollout-als-Organisation">Rollout-als-Organisation:</a> Dieser Abschnitt dient als erster Einstieg in das Projekt und soll den Grundstein für eine weitere Auseinandersetzung mit eben diesem ermöglichen.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Framework-Nutzung">Framework Nutzung:</a> Hier wird erläutert welche Frameworks für die Entwicklung der Software verwendet wurden.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Allgemein">Modelle:</a> Ein Einblick in die Prozesse und Hintergrundstrukturen der Software.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Flutter-Tipps-&-Tricks">Flutter-Tipps-&-Tricks:</a> Eine simple Einführung und Hinweise in die Grundlegenden Elemente der Flutter-Entwicklungsumgebung.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Weiteres-Vorgehen">Weiteres Vorgehen:</a> Sollten Sie interessiert sein an der Zukunft des Projektes oder Anregungen zur weiteren Entwicklung suchen, finden Sie genau das hier.

### 2.2. Frontend

#### 2.2.1. App

Ein Einblick in die Funktionalitäten des Frontends der App:

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-App">Benutzeranleitung-App:</a> Die Bedienungsanleitung für alle Endnutzer:innen der App. Wie werden Termine gebucht? Wo finde ich weitere Funktionalitäten?

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-App">Installationsanweisung-App:</a> Der beste Weg um den Quellcode der App zu installieren. Dieser Schritt wird benötigt bevor Anpassungen durchgeführt werden können.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/App-Konfiguration">App-Konfiguration:</a> Hier werden die einzelnen Anpassungsmöglichkeiten der App genau erläutert. Dies erleichtert die Anpassung der App an die persönlichen Designvorstellungen.

#### 2.2.2. Verwaltungsoberfläche

Ein Einblick in die Funktionalitäten des Frontends der Verwaltungsoberfläche:

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-Verwaltungsoberfl%C3%A4che">Benutzeranleitung-Verwaltungsoberfläche:</a> Eine Anleitung wie Termine, Sprachen und Fragen in der Verwaltungsoberfläche gemanaged werden können. 

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-Verwaltungsoberfl%C3%A4che">Installationsanweisung-Verwaltungsoberfläche:</a> Zur Verwendung der Verwaltungsoberfläche muss diese installiert werden.

### 2.3. Backend

Diese Texte befassen sich mit dem Backend der Software-Lösung:

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-Backend">Installationsanweisung-Backend:</a> Eine Anleitung zur Installation des Backends. Dies bedeutet welche Software wird dafür benötigt und welche Einstellungen müssen getroffen werden.

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Backend-API-Dokumentation">Backend-API-Dokumentation:</a> Eine Auflistung aller API-Endpunkte und deren Anforderungen.

<br><br><br><br><br>

FILE-Links:

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki">Home</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/App-Konfiguration">App-Konfiguration</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Backend-API-Dokumentation">Backend-API-Dokumentation</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-App">Benutzeranleitung-App</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-Verwaltungsoberfl%C3%A4che">Benutzeranleitung-Verwaltungsoberfläche</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Flutter-Tipps-&-Tricks">Flutter-Tipps-&-Tricks</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Framework-Nutzung">Framework Nutzung</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-App">Installationsanweisung-App</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-Backend">Installationsanweisung-Backend</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Installationsanweisung-Verwaltungsoberfl%C3%A4che">Installationsanweisung-Verwaltungsoberfläche</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Modelle-Allgemein">Modelle</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Rollout-als-Organisation">Rollout-als-Organisation</a>

<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Weiteres-Vorgehen">Weiteres Vorgehen</a>
