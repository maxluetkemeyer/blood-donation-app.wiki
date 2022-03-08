# Backend Installation
## Manuelle Installation
Requirements: 

Docker 

Python Version 3.9

Packages:





Diese Packages können manuell installiert werden, oder indem man den Befehl 

`pip install -r requirements.txt`

 einmal im userApi Ordner und einmal im adminApi Order ausführt. 

Anschließend muss der Redisserver gestartet werden. 

`docker run -p 6379:6379 -d redis:5` 

Nun muss die Datenbank initialisiert werden mit:  

`python3 manage.py makemigrations` danach 
`python3 manage.py migrate`. 

Anschließend wird der Server mit `python3 manage.py runserver` gestartet.