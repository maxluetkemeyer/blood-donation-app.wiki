 # Installationsanweisung App

 ---

Im Folgenden wird die Installation der App erklärt, führen Sie die aufgeführten Schritte in der hier angegebenen Reihenfolge durch, anschließend können Sie auf ihrem Rechner lokal eine Testversion der App ausführen und den Quellcode nach Ihrem Belieben einsehen und verändern. Eine Anleitung zur Benutzung der App können Sie im Wiki in der 
<a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Benutzeranleitung-Verwaltungsoberfl%C3%A4che">Benutzeranleitung App</a> finden.

## Inhaltsverzeichnis

- [Installationsanweisung App](#installationsanweisung-app)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Den Quell-Code von Git herunterladen](#1-den-quell-code-von-git-herunterladen)
  - [2. Android-Studio installieren](#2-android-studio-installieren)
  - [3. Flutter installieren](#3-flutter-installieren)
  - [4. Die passende IDE](#4-die-passende-ide)
  - [5. Letzte Vorbereitungen](#5-letzte-vorbereitungen)
  - [6. Starten der App](#6-starten-der-app)
   
## 1. Den Quell-Code von Git herunterladen:
            
Zunächst müssen Sie den Quell-Code der App herunterladen, hierzu klonen Sie das Git Repository der Blutspende-App, dieses finden Sie <a href="https://github.com/maxluetkemeyer/blood-donation-app">hier</a>. Alle Dateien, die Sie für die Bearbeitung, Veränderung oder auch Veröffentlichung der App benötigen, sind in diesem Repository enthalten. Welche Dateien Sie speziell für bestimmte Aspekte der App ändern oder anpassen müssen, können Sie im Wiki in den <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/App-Konfiguration">App-Konfigurationen</a> nachlesen.
       
## 2. Android-Studio installieren:
           
Zunächst müssen Sie <a href="https://developer.android.com/studio">hier</a> die entsprechende Installationsdatei herunterladen. Nach der Installation öffnen Sie Android-Studio und wählen im <a href="https://developer.android.com/studio/intro/update">„SDK-Manager“</a> die neueste „Android SDK“, „Android SDK Command-line Tools“ und „Android SDK Build-Tools“ aus.
        
## 3. Flutter installieren:
           
Hierzu folgen Sie am besten der gut dokumentierten Installationsanleitung von Flutter, diese finde Sie <a href="https://docs.flutter.dev/get-started/install">hier</a>.
        
## 4. Die passende IDE:
            
Zur Entwicklung des Projekts wurde die IDE Visual Studio Code genutzt, diese ist sehr umfangreich und bietet viele Erweiterungsmöglichkeiten, daher empfehlen wir die Nutzung dieser IDE. Sie können diese <a href="https://visualstudio.microsoft.com/de/downloads/">hier</a> herunterladen. Nach der Installation der IDE sollte diese geöffnet werden und die **Flutter** und **Dart** Erweiterung installiert werden. 
        
## 5. Letzte Vorbereitungen:
            
Öffnen Sie nun das Projekt in Visual Studio Code und starten Sie einen neuen Terminal oder öffnen Sie eine Kommandozeile im Projektordner. Führen Sie anschließend den Befehl 
```
flutter pub get
```
aus.  Hierdurch werden alle Packages, die das Projekt benötigt installiert.
        
## 6. Starten der App:
           
Um das Projekt als Android-App auszuführen, muss zunächst über Android-Studio ein virtuelles Android-Gerät angelegt werden dies ist mithilfe des „Device-Managers“ möglich. Nachdem das Gerät angelegt wurde, kann es nun in der Visual Studio Code IDE unten rechts, unter dem vorher in Android-Studio definierten Namen, als „Device“ ausgewählt werden. Zum Ausführen kann nun im Terminal der Befehl 
```
flutter run
``` 
ausgeführt.