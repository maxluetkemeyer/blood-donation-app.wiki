# Installationsanweisung Backend

---

//TODO: Mehr, was macht unser Backend, wie ist es logisch eingeteilt, link zu Repository

Das Backend ist die Software, die mit den Daten arbeitet und diese speichert. In unserem Fall ist dies ein Server, der sowohl mit der adminApi als auch mit der userApi kommuniziert. Die Software, die auf diesem Server läuft, braucht folgende Dinge:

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


