# Rollout als Organisation
___

## 1. Grundsätzliches

Bitte beachten sie: Diese Softwareanwendungen wurden durch Studierende entwickelt und es wird keine Haftung übernommen. Ob und wie die Software verwendet werden kann, ist in der Lizenz festgehalten. Da auch andere OpenSource Quellen verwendet werden, müssen außerdem diese jeweiligen Lizenzen beachtet werden.

Für den Rollout als Organisation müssen nacheinander verschiedenste Sachen angepasst werden. Die Grundlegenden Anpassungen sind die Assets der App, also Bilder und Texte und die Verbindung mit dem Backend.

## 2. Reihenfolge der Tätigkeiten

### 2.1 Aufsetzen des Backends

Für das Backend empfehlen wir eine Virtualisierung eines Debian/ Ubuntu Servers. Für unsere Lösung werden keine enormen Rechen- oder Speicherkapazitäten gebraucht, weswegen eine Virtualisierung durchaus ausreichen sollte.

Ist der Server einsatzbereit kann mit der Installation als Docker Container fortgesetzt werden. Hierfür sollte die neuste Docker und Docker Compose Version installiert werden. Dafür einfach den Anweisungen von Docker folgen. <br>
https://docs.docker.com/engine/install/ <br>
https://docs.docker.com/compose/install/

Nach der Docker installation empfehlen wir noch die Installation von nginx als reverse-proxy um die User-API auch über https auf der Transportebene zu verschlüsseln. Hier muss dann das SSL Modul aktiviert werden und eine manuelle *location* angelegt werden. Diese könnte nach außen vom Port 5000 erreicht werden und lokal auf den Port 5001 (bzw. auf welchem Port dann der Docker Container der User-API läuft).<br>
https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

Als letzten Schritt muss das Backend heruntergeladen werden. Dafür einfach das Repository des Backends clonen und in den Branch docker-2 wechseln. In der *docker-compose* Konfigurationsdatei können dann die öffentlichen Ports und der API-Token festgelegt werden. Da der Token aber auch für die erstellung des Dockerimages notwendig ist, muss auch in dem Dockerfile der User-API der Token eingetragen werden. Sind die Konfigurationen abgeschlossen kann das Backend gestart werden.

Das Backend lässt starten mit dem Befehl:
```
docker-compose up -d
```
Das Argument -d steht für "detached", sodass der Containerverbund im Hintergrund gestartet wird.<br>
Der Programmlog lässt sich wie folgt einsehen:
```
docker-compose logs
```
Der Verbund lässt sich stoppen mit:
```
docker-compose down
```



1. Laden sie den Softwarecode herunter. 
2. Konfigurieren sie das Erscheinungsbild (Texte und Bilder). Informationen hierzu finden sie im Abschnitt "Erste Konfiguration App". Wir empfehlen die Bearbeitung via VSCode.
3. Für die Veröffentlichung in den gängigen App-stores beachten sie bitte die jeweiligen Bestimmungen.<br>Weitere Informationen unter:<br> 
https://developer.apple.com/ios/submit/<br> 
https://developer.android.com/studio/publish
4. Installieren sie die Backend technologie auf einem Server und prüfen sie die Funktionalität. Einzelne Keys müssen hierfür je nach System angepasst werden. Weitere Informationen, wie z.B. der Aufbau der API, finden sie im Abschnitt "Backend API".

## 3. Weitere Informationen

Informationen zur Bedienung der einzelnen Anwendungen finden sie in den jeweiligen Benutzeranleitungen. Im Zusammenhang damit empfehlen wir Mitarbeiter:innen bezüglich der neuen Software zu schulen. Somit kann der eigentliche Grundgedanke hinter dem Projekt, die Vereinfachung der Terminbuchung für eine Blutspende, erfüllt werden.

