# Installationsanweisung Backend

---

//TODO: Mehr, was macht unser Backend, wie ist es logisch eingeteilt, link zu Repository

Im Gegensatz zur App und der Verwaltungsoberfläche bildet das Backend keine Benutzeroberfläche für Blutspender/innen oder Mitarbeitende der Blutspende-Einrichtung selbst, sondern eine Schnittstelle zur Datenbank und bestimmten Funktionalitäten, die diese Benutzeroberflächen erst ermöglicht. Diese Schnittstelle wird „API“ (Application Programming Interface) genannt. Um eine funktionsfähige App und Verwaltungsoberfläche zu gewährleisten, muss dieses Backend parallel auf einem Server laufen, um so die Anfragen der App als auch die der Verwaltungsoberfläche verarbeiten zu können.</br>
Jede Aktion der App und Verwaltungsoberfläche, die Daten der Datenbank abruft oder verändert, muss mit dem Backend und somit der „API“ kommunizieren, dies geschieht über sogenannte Endpunkte.</br>
Da die Aktionen, die Endnutzer der App oder Mitarbeitende der Einrichtung ausführen, sich in ihren Rechten, in Bezug auf Zugriff auf die Datenbank, unterscheiden existieren im Backend zwei „APIs“, eine für die App und eine für die Verwaltungsoberfläche, um somit verschiedene Aktionen für verschiedene Rollen an Nutzern zu ermöglichen (z. B. sollte ein Blutspender nicht eine Terminanfrage annehmen können).</br>
Damit die Verwaltungsoberfläche durchgehend aktualisiert wird und Terminanfragen von Blutspendern in Echtzeit angezeigt werden basieren die Endpunkte der sogenannten „Admin-API“ (API für die Verwaltungsoberfläche) nicht auf dem HTTPS-Protokoll sondern auf dem WebSocket-Protokoll. Dieses Protokoll ermöglicht eine bidirektionale Verbindung, somit kann das Backend automatisch die Verwaltungsoberfläche aktualisieren, ohne zuvor einen Request von dieser erhalten haben zu müssen, wie es sonst über HTTPS nötig ist.</br>
Eine Übersicht über alle Endpunkte des Backends kann im Wiki in der <a href=https://github.com/maxluetkemeyer/blood-donation-app/wiki/Backend-API-Dokumentation>backend API Dokumentation</a> gefunden werden.</br>
Im Folgenden können Sie nun nachlesen, wie Sie das Backend auf ihrem System installieren und aufsetzen können. Nachdem Sie alle hier aufgeführten Schritte in der angegebenen Reihenfolge ausgeführt haben, können Sie das Backend auf ihrem Rechner lokal bearbeiten und nach Belieben verändern.


## Inhaltsverzeichnis

- [Installationsanweisung Backend](#installationsanweisung-backend)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Notwendige Installationen:](#1-notwendige-installationen)
  - [2. zu installierende Pakete:](#2-zu-installierende-pakete)
  - [3. Manuelle Installation](#3-manuelle-installation)
  - [4. Installation mit Docker](#4-installation-mit-docker)

## 1. Notwendige Installationen:

- [Docker](https://www.docker.com/get-started)
- [Python Version 3.9](https://www.python.org/downloads/)

## 2. zu installierende Pakete:

- Django>=3.0,<4.0
- psycopg2>=2.8
- mysqlclient
- channels
- djangorestframework
- markdown
- django-filter
- channels_redis
- djangochannelsrestframework
- django_crontab


## 3. Manuelle Installation

Als allererstes muss das Git Projekt  geklont werden. [https://github.com/Deebronee/Blooddonation-backend](https://github.com/Deebronee/Blooddonation-backend)

Diese Packages können manuell installiert werden, oder indem man den Befehl 

```
pip install -r requirements.txt
```

 einmal im userApi Ordner und einmal im adminApi Order ausführt. Anschließend muss der Redisserver gestartet werden. 

```
docker run -p 6379:6379 -d redis:5
```

Nun muss die Datenbank initialisiert werden mit:  

```
python3 manage.py makemigrations
``` 
danach 

```
python3 manage.py migrate
```
 

Anschließend wird der Server mit 
```
python3 manage.py runserver
```
gestartet.

## 4. Installation mit Docker

//TODO: Was ist Docker?

Für die Installation mit Docker ist die Installation von:

[Docker](https://www.docker.com/get-started)

und 

[Docker-compose](https://docs.docker.com/compose/install/ )

Benötigt.

Des Weiteren muss das Git Projekt [https://github.com/Deebronee/Blooddonation-backend](https://github.com/Deebronee/Blooddonation-backend) geklont werde. Danach muss in den Docker-2 Branch gewechselt werden. In diesem wird nun der Befehl: 

```
docker-compose up
```

Eingegeben. 


