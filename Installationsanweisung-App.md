 # Installationsanweisung App

 ---

Im Folgenden wird die Installation der App erklärt, führen Sie die aufgeführten Schritte in der hier angegebenen Reihenfolge durch, anschließend können Sie auf ihrem Rechner lokal eine Testversion der App ausführen und den Quellcode nach Ihrem Belieben einsehen und verändern.

## Inhaltsverzeichnis

- [Installationsanweisung App](#installationsanweisung-app)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [Den Quell-Code von Git herunterladen:](#den-quell-code-von-git-herunterladen)
  - [1. Android-Studio installieren:](#1-android-studio-installieren)
  - [2. Flutter installieren:](#2-flutter-installieren)
  - [3. Die passende IDE:](#3-die-passende-ide)
  - [4. Letzte Vorbereitungen:](#4-letzte-vorbereitungen)
  - [5. Starten der App:](#5-starten-der-app)
   
## Den Quell-Code von Git herunterladen:
            
//TODO: GIT REPOSITORY ERKLÄREN, Verweis auf WIKI der APP, eventuell zur Benutzeranleitung der APP
<a href="https://github.com/maxluetkemeyer/blood-donation-app">Git Repository</a>
       
## 1. Android-Studio installieren:
           
Zunächst müssen Sie <a href="https://developer.android.com/studio">hier</a> die entsprechende Installationsdatei herunterladen. Nach der Installation öffnen Sie Android-Studio und wählen im <a href="https://developer.android.com/studio/intro/update">„SDK-Manager“</a> die neueste „Android SDK“, „Android SDK Command-line Tools“ und „Android SDK Build-Tools“ aus.
        
## 2. Flutter installieren:
           
Hierzu folgen Sie am besten der gut dokumentierten Installationsanleitung von Flutter, diese finde Sie <a href="https://docs.flutter.dev/get-started/install">hier</a>.
        
## 3. Die passende IDE:
            
Zur Entwicklung des Projekts wurde die IDE Visual Studio Code genutzt, diese ist sehr umfangreich und bietet viele Erweiterungsmöglichkeiten, daher empfehlen wir die Nutzung dieser IDE. Sie können diese <a href="https://visualstudio.microsoft.com/de/downloads/">hier</a> herunterladen. Nach der Installation der IDE sollte diese geöffnet werden und die **Flutter** und **Dart** Erweiterung installiert werden. 
        
## 4. Letzte Vorbereitungen:
            
Öffnen Sie nun das Projekt in Visual Studio Code und starten Sie einen neuen Terminal oder öffnen Sie eine Kommandozeile im Projektordner. Führen Sie anschließend den Befehl 
```
flutter pub get
```
aus.  Hierdurch werden alle Packages, die das Projekt benötigt installiert.
        
## 5. Starten der App:
           
Um das Projekt als Android-App auszuführen, muss zunächst über Android-Studio ein virtuelles Android-Gerät angelegt werden dies ist mithilfe des „Device-Managers“ möglich. Nachdem das Gerät angelegt wurde, kann es nun in der Visual Studio Code IDE unten rechts, unter dem vorher in Android-Studio definierten Namen, als „Device“ ausgewählt werden. Zum Ausführen kann nun im Terminal der Befehl 
```
flutter run
``` 
ausgeführt.