//TODO: Welche Frameworks verwendet

//TODO: Warum wir die verwendet haben

# Genutzte Frameworks

- Flutter
- Django
- Docker

## Inhaltsverzeichnis

- [Genutzte Frameworks](#genutzte-frameworks)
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

Bei der Entwicklung des Frontends haben wir insbesondere das Framework Flutter verwendet.

### 1.1 Flutter

Flutter ist ein Framework von Google, welches für die Entwicklung von Apps optimiert ist. Mit Flutter können Apps entwickelt werden, die sowohl auf Android, als auch auf iOS Endgeräten laufen. Zusätzlich können diese auch über einen gewöhnlichen Browser aufgerufen werden.

### 1.2. Warum Flutter

Wir haben uns für die Nutzung von Flutter entschieden, da man gleichzeitig eine Android-App, eine iOS-App und eine Management Web-App erstellen kann. Zwischen den einzelnen Versionen gibt es nur kleine Unterschiede, wodurch die Programmierung schnell erfolgen kann. Weiterhin arbeitet Flutter mit der Programmiersprache Dart, welche vergleichsweise leicht zu Lernen ist.

## 2. Backend

Um unser Backend zu implementieren haben wir uns für Django entschieden. Mit Django wird unsere REST-API, der Websocket-Server, sowie unsere Datenbanken implementiert.

### 2.1. Django

Django ist ein Framework, welches mit der Programmiersprache Python genutzt werden kann. Mit Django können unter vielem Anderem auch Datenbanken angelegt und verwaltet werden. 

### 2.2. Warum Django

Die Nutzung von Django für unser Backend hat sich angeboten, da Django viele Add-Ons und Frameworks beinhaltet. So haben wir unsere REST-API mit dem "Django REST framework" umgesetzt. Zusätzlich wurde Django 2005 veröffentlicht, wodurch es häufig getestet wurde und somit als sicher angesehen werden kann.

## 3. Netzwerkarchitektur

Unsere Netzwerkarchitektur wird durch einen Docker Container bereitgestellt.

### 3.1. Docker

Docker bietet eine Umgebung, in der mehrere Dateien in einem Container zusammengefasst werden können. Weiterhin wird eine Laufzeitumgebung für Softwareanwendungen bereitgestellt.

### 3.2. Warum Docker

Wir haben uns dazu entschieden, unser Backend und unsere Datenbank in einem Container zusammenzufassen. Auf diese Weise haben wir eine isolierte Umgebung, in der innerhalb das Backend mit den Datenbanken interagieren kann. Durch die Containerisierung wird ebenfalls die Entwicklung erleichtert, da es weniger Umgebungsbrüche gibt. Zusätzlich kann unsere Netzwerkarchitektur auf diese Weise einfach bereitgestellt werden und mögliche Nutzer müssen nur den Container installieren.