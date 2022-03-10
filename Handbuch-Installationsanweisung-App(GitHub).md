 <h2>
        Im Folgenden wird die Installation der App erklärt, 
        führen Sie die aufgeführten Schritte in der hier angegebenen 
        Reihenfolge durch, anschließend können Sie auf ihrem Rechner 
        lokal eine Testversion der App ausführen und den Quellcode 
        nach Ihrem Belieben einsehen und verändern.
    </h2>
    <ol>
        <li>
            <h3>
                Den Quell-Code von Git herunterladen:
            </h3>
            <a href="https://github.com/maxluetkemeyer/blood-donation-app">Git Repository</a>
        </li>
        <li>
            <h3>
                Android-Studio installieren:
            </h3>
            Zunächst müssen Sie 
            <a href="https://developer.android.com/studio">hier</a> 
            die entsprechende Installationsdatei herunterladen. 
            Nach der Installation öffnen Sie Android-Studio und wählen 
            im „SDK-Manager“ die neueste „Android SDK“, „Android SDK 
            Command-line Tools“ und „Android SDK Build-Tools“ aus.
        </li>
        <li>
            <h3>
                Flutter installieren:
            </h3>
            Hierzu folgen Sie am besten der gut dokumentierten 
            Installationsanleitung von Flutter, diese finde Sie 
            <a href="https://docs.flutter.dev/get-started/install">hier</a>.
        </li>
        <li>
            <h3>
                Die passende IDE:
            </h3>
            Zur Entwicklung des Projekts wurde die IDE Visual Studio Code 
            genutzt, diese ist sehr umfangreich und bietet viele Erweiterungsmöglichkeiten, 
            daher empfehlen wir die Nutzung dieser IDE. Sie können diese 
            <a href="https://visualstudio.microsoft.com/de/downloads/">hier</a>  
            herunterladen. Nach der Installation der IDE sollte diese geöffnet werden 
            und die Flutter und Dart Erweiterung installiert werden. 
        </li>
        <li>
            <h3>
                Letzte Vorbereitungen:
            </h3>
            Öffnen Sie nun das Projekt in Visual Studio Code und starten Sie 
            einen neuen Terminal oder öffnen Sie eine Kommandozeile im Projektordner. 
            Führen Sie anschließend den Befehl „flutter pub get“ aus.  Hierdurch 
            werden alle Packages, die das Projekt benötigt installiert.
        </li>
        <li>
            <h3>
                Starten der App:
            </h3>
            Um das Projekt als Android-App auszuführen, muss zunächst über 
            Android-Studio ein virtuelles Android-Gerät angelegt werden dies 
            ist mithilfe des „Device-Managers“ möglich. Nachdem das Gerät 
            angelegt wurde, kann es nun in der Visual Studio Code IDE unten 
            rechts, unter dem vorher in Android-Studio definierten Namen, als 
            „Device“ ausgewählt werden. Zum Ausführen kann nun im Terminal 
            der Befehl „flutter run“ ausgeführt.
        </li>
    </ol>