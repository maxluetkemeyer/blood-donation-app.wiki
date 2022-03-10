<h2>
    Im Folgenden wird die Installation der Verwaltungsoberfläche erklärt, 
    führen Sie die aufgeführten Schritte in der hier angegebenen Reihenfolge durch, 
    anschließend können Sie eine Testversion der Verwaltungsoberfläche auf Ihrem 
    Rechner lokal ausführen und den Quellcode nach Ihrem Belieben einsehen und verändern.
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
            Flutter installieren:
        </h3>
        Hierzu folgen Sie am besten der gut dokumentierten Installationsanleitung von Flutter, diese finde Sie 
        <a href="https://docs.flutter.dev/get-started/install">hier</a>.<br>
        Da das Admin-Interface nur als Web-App genutzt wird muss hier nicht zwangsmäßig Androi-Studio installiert 
        werden und Probleme die diesbezüglich beim Ausführen des Befehls „flutter doctor“ ausgegeben werden können ignoriert werden.
    </li>
    <li>
        <h3>   
            Die passende IDE:
        </h3>
        Zur Entwicklung des Projekts wurde die IDE Visual Studio Code genutzt, diese ist sehr 
        umfangreich und bietet viele Erweiterungsmöglichkeiten, 
        daher empfehlen wir die Nutzung dieser IDE. Sie können diese 
        <a href="https://visualstudio.microsoft.com/de/downloads/">hier</a> 
        herunterladen. Nach der Installation der IDE sollte diese geöffnet werden 
        und die Flutter und Dart Erweiterung installiert werden.
    </li>
    <li>
        <h3>
            Letzte Vorbereitungen:
        </h3>
        Öffnen Sie nun das Projekt in Visual Studio Code und starten Sie einen neuen Terminal 
        oder öffnen Sie eine Kommandozeile im Projektordner. Führen Sie anschließend den Befehl 
        „flutter pub get“ aus.  Hierdurch werden alle Packages, die das Projekt benötigt installiert.
    </li>
    <li>
        <h3>
            Starten der App:
        </h3>
        Um das Projekt als Web-App auszuführen, muss in der Visual Studio Code IDE unten rechts 
        als „Device“ ein Web-Browser ausgewählt werden. Nun kann im Terminal der Befehl „flutter 
        run“ ausgeführt werden.
    </li>
</ol>
<br>
Verknüpfung ans backend