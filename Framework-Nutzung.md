# Frameworks

## Inhaltsverzeichnis

- [Frameworks](#frameworks)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Frontend](#1-frontend)
    - [1.1 Flutter](#11-flutter)
    - [1.2. Warum Flutter](#12-warum-flutter)
  - [2. Backend](#2-backend)
    - [2.1. Django](#21-django)
    - [2.2. Warum Django](#22-warum-django)
  - [3. Netzwerkarchitektur](#3-netzwerkarchitektur)
    - [3.1. Docker](#31-docker)
    - [3.2. Warum Docker](#32-warum-docker)

## 1. Frontend

Für die Erstellung der Verwaltungsoberfläche und der App wurde durch das Framework Flutter eingesetzt. Was Flutter ist und wieso wir uns für dieses Frontend-Framework entschieden haben, wird im Folgenden erklärt.

### 1.1 Flutter

Flutter ist ein kostenloses Open-Source UI-Toolkit zur Erstellung von Apps von Google, das auf der Programmiersprache Dart basiert. Das Toolkit besteht einerseits aus einer SDK (Software Development Kit), das mehrere Hilfsmittel zur Entwicklung von Apps anbietet und andererseits aus einem Framework bzw. einer UI-Bibliothek, die auf UI-Elementen (Widgets) basiert. 

### 1.2. Warum Flutter

Der größte Vorteil von Flutter ist die deutlich vereinfachte Multiplattform-Entwicklung. Flutter erlaubt es auf einer einzigen Codebasis alle relevanten Plattformen wie iOS, Android und Web abzudecken. Die mitgebrachte UI-Bibliothek stellt außerdem viele anpassbare Funktionalitäten bereit, was weiterhin zur Reduzierung des Codeaufwands beiträgt. Zur selben Zeit kann dadurch ein sogenanntes "Brand Design", oder genauer ein auf allen Plattformen gleiches Design beibehalten werden, was auch für dieses Projekt gewünscht war. 
Darüber hinaus ist Flutter leicht erlernbar, insbesondere für Programmierer aus anderen bekannten Programmiersprachen wie Java, Python oder C# stellt die Umstellung auf Dart aufgrund der Ähnlichkeit keine Herausforderung dar. Zusätzlich hat Flutter eine sehr ausführliche [Dokumentation](https://docs.flutter.dev/) und eine große Community, die bei Problemen aushelfen kann.
## 2. Backend

Das Backend wurde auf Basis des Frameworks Django geschrieben. Was das Backend-Framework Django ist und wieso wir uns für Django entschieden haben, wird im Folgenden erklärt.

### 2.1. Django

Django ist ein kostenloses Open-Source Web-Framework, basierend auf der Programmiersprache Python. Das Web-Framework ist von erfahrenden Entwickler erstellt worden und derart konzipiert, die schwierigsten Disziplinen der Webentwicklung zu übernehmen, sodass der Fokus auf das Programmieren der tatsächlichen App liegen kann.

### 2.2. Warum Django

In Django lässt sich alles wiederfinden, was für die Webentwicklung relevant ist ("Batteries included"). Hierbei ist besonders durch Django bereitgestellte Sicherheitsaspekt von besonderer Relevanz, da durch Django alleine viele Sicherheitsschwachstellen gedeckt werden können. Zusätzlich bietet Django Middleware-Support, was für das Verschlüsselungskonzept eingesetzt wird. Außerdem lassen sich weitere Toolkits, wie z.B. das ["Django REST framework"](https://www.django-rest-framework.org/) hinzufügen, die weiteren Programmieraufwand reduzieren. 
Dementsprechend können bei Django beliebig Dinge angepasst oder hinzugefügt werden, was das Framework vielseitig einsetzbar macht. In diesem Fall wird Django für die Umsetzung und Instandhaltung einer REST-API, einer Websocket-API und der Datenbank genutzt.  
Zuletzt gilt zu sagen, dass sich Django über lange Zeit von vielen Entwicklern genutzt und getestet wurde und sich bis heute gut bewährt hat. Wie schon bei Flutter steht auch hinter Django eine große Community und eine ausführliche [Dokumentation](https://docs.djangoproject.com/en/4.0/).

## 3. Netzwerkarchitektur

Unsere Netzwerkarchitektur wird durch einen Docker Container bereitgestellt. Was Docker ist und wieso wir uns für die Containerlösung mit Docker entschieden haben, wird im Folgenden erklärt.

### 3.1. Docker

Docker bietet eine Umgebung, in der mehrere Dateien in einem Container zusammengefasst werden können. Weiterhin wird eine Laufzeitumgebung für Softwareanwendungen bereitgestellt.

### 3.2. Warum Docker

Wir haben uns dazu entschieden, unser Backend und unsere Datenbank in einem Container zusammenzufassen. Auf diese Weise haben wir eine isolierte Umgebung, in der innerhalb des Backendes mit den Datenbanken interagieren kann. Durch die Containerisierung wird ebenfalls die Entwicklung erleichtert, da es weniger Umgebungsbrüche gibt. Zusätzlich kann unsere Netzwerkarchitektur auf diese Weise einfach bereitgestellt werden und mögliche Nutzer müssen nur den Container installieren.