# Installationsanweisung Verwaltungsoberfläche

---
    
Im Folgenden wird die Installation der Verwaltungsoberfläche erklärt, führen Sie die aufgeführten Schritte in der hier angegebenen Reihenfolge durch, anschließend können Sie eine Testversion der Verwaltungsoberfläche auf ihrem Rechner lokal ausführen und den Quellcode nach Ihrem Belieben einsehen und verändern. Eine Anleitung zur Benutzung der Verwaltungsoberfläche können Sie im Wiki in der 
<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-Verwaltungsoberfl%C3%A4che">Benutzeranleitung Verwaltungsoberfläche</a> finden.

## Inhaltsverzeichnis

- [Installationsanweisung Verwaltungsoberfläche](#installationsanweisung-verwaltungsoberfläche)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Den Quell-Code über Git herunterladen:](#1-den-quell-code-über-git-herunterladen)
  - [2. Flutter installieren:](#2-flutter-installieren)
  - [3. Die passende IDE:](#3-die-passende-ide)
  - [4. Letzte Vorbereitungen:](#4-letzte-vorbereitungen)
  - [5. Starten der App:](#5-starten-der-app)


## 1. Den Quell-Code über Git herunterladen:

Zunächst müssen Sie den Quell-Code der Verwaltungsoberfläche herunterladen, hierzu klonen Sie das Git Repository der Blutspendeverwaltungsoberfläche, dieses finden Sie <a href="https://github.com/maxluetkemeyer/blood-donation-admin">hier</a>. 
Alle Dateien, die Sie für die Bearbeitung, Veränderung oder auch veröffentlichung der Verwaltungsoberfläche benötigen sind in diesem Repository enthalten. 
   
## 2. Flutter installieren:
        
Hierzu folgen Sie am besten der gut dokumentierten Installationsanleitung von Flutter, diese finde Sie <a href="https://docs.flutter.dev/get-started/install">hier</a>. Da das Admin-Interface nur als Web-App genutzt wird muss hier nicht zwangsmäßig Android-Studio installiert werden und Probleme die diesbezüglich beim Ausführen des Befehls 
```
flutter doctor
```
ausgegeben werden können ignoriert werden.
     
## 3. Die passende IDE:
       
Zur Entwicklung des Projekts wurde die IDE Visual Studio Code genutzt, diese ist sehr umfangreich und bietet viele Erweiterungsmöglichkeiten, daher empfehlen wir die Nutzung dieser IDE. Sie können diese <a href="https://visualstudio.microsoft.com/de/downloads/">hier</a> herunterladen. Nach der Installation der IDE sollte diese geöffnet werden und die **Flutter** und **Dart** Erweiterung installiert werden.
   
## 4. Letzte Vorbereitungen:
        
Öffnen Sie nun das Projekt in Visual Studio Code und starten Sie einen neuen Terminal oder öffnen Sie eine Kommandozeile im Projektordner. Führen Sie anschließend den Befehl 
```
flutter pub get
```
aus.  Hierdurch werden alle Packages, die das Projekt benötigt installiert.
    
## 5. Starten der App:
  
Um das Projekt als Web-App auszuführen, muss in der Visual Studio Code IDE unten rechts als „Device“ ein Web-Browser ausgewählt werden. Nun kann im Terminal der Befehl 
```
flutter run
```
ausgeführt werden.
    