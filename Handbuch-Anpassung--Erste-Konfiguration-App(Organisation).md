# App-Konfiguration
___

In dem folgenden Wiki Abschnitt, wird erklärt, wie jede Blutspendeeinrichtung die App und auch die Verwaltungsoberfläche konfigurieren und anpassen kann. Dafür gibt es einige Möglichkeiten, wie Logos, Wortwahl, oder auch ganze Fragen im FAQ ändern. Damit all diese Editierungsmöglichkeiten erreichbar sind, müssen zunächst die App, die Verwaltungsoberfläche und das Backend installiert werden. Dafür gibt es das <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch Installationsanweisung-App(GitHub)">Handbuch: Installationsanweisung App(GitHub)</a>, das <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch-Installationsanweisung-Admininterface(GitHub)">Handbuch: Installationsanweisung Verwaltungsoberfläche(GitHub)</a> und zuletzt das <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch-Installationsanweisung-Backend">Handbuch Installationsanweisung Backend</a>. 

Wenn all diese Schritte erfolgreich durchgeführt wurden, kann mit der Konfiguration begonnen werden.

## Inhaltsverzeichnis

- [App-Konfiguration](#app-konfiguration)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. User-Frontend](#1-user-frontend)
    - [1.1 Localization](#11-localization)
      - [Neue Sprachen hinzufügen](#neue-sprachen-hinzufügen)
      - [Neue Inhalte in vorhandenen Dateien](#neue-inhalte-in-vorhandenen-dateien)
    - [1.2 Bilder](#12-bilder)
    - [1.3 Theme](#13-theme)
  - [2. Admin-Frontend](#2-admin-frontend)
    - [2.1 Settings](#21-settings)
      - [2.1.1 FAQ](#211-faq)
      - [2.1.2 Donation Questions](#212-donation-questions)
    - [2.2 Localization](#22-localization)
    - [2.3 Theme](#23-theme)
        - [theme.dart](#themedart)


---

## 1. User-Frontend

Das User-Frontend bildet neben dem Admin-Frontend, unsere App aus der Sicht der tatsächlichen Nutzer. Dabei stellt das User-Frontend die App dar, die der Nutzer tatsächlich benutzt, um einen Termin zu buchen. Wie diese App funktioniert, wird im <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch-Benutzeranleitung-App">Handbuch: Benutzeranleitung-App</a> erklärt.

### 1.1 Localization

Localization erlaubt es uns, unsere App in mehreren Sprachen anzubieten, ohne jedes Mal die eingestellte Sprache prüfen zu müssen. Im Hintergrund wird die Einstellungssprache des Gerätes herausgefunden, und dann wird in den entsprechenden Dateien nach dem eingestellten Begriff oder Wortlaut gesucht.

Diese Dateien können bearbeitet und erweitert werden. Wie das funktioniert, wird im Anschluss erklärt.

#### Neue Sprachen hinzufügen

Um neue Sprachen hinzuzufügen, muss die Datei kopiert werden und die Textfelder müssen bearbeitet werden. Dabei wird eine Fehlermeldung auftreten, die über zwei Schritte entfernt wird.

Zunächst müssen alle Pakete neu geladen werden, mit ```flutter pub get```, oder die *pubspec.yaml* Datei muss in VSCode gespeichert werden, was denselben Effekt hat.

Damit VSCode's [interner linter](https://docs.flutter.dev/development/tools/vs-code) mit dieser neuen Datei arbeiten kann, muss das Fenster einmal geschlossen werden. Wenn man nun das Fenster wieder öffnet, kann die neue Sprache problemlos eingesetzt werden.

#### Neue Inhalte in vorhandenen Dateien

Falls man neue Wörter und Sätze zu dem Programm hinzufügen möchte, wegen neuen Features oder aus anderen Gründen, muss diese Editierung in allen *.arb* Dokumenten stattfinden. Sonst betitelt flutter diese Änderungen als fehlerhaft und kompiliert nicht.

Wenn man bei allen Dokumenten die neuen Inhalte hinzugefügt wurden, dann wird genauso verfahren, wie bei dem [Hinzufügen einer neuen Sprache](#neue-sprachen-hinzufügen)

**Beispielhaft: Localization**

<table>
<tr>
<td>

**Path zu den Localization Dateien**

</td>
<td>

**Inhalt der Localization Dateien**

</td>
</tr>
<tr>
<td>

```
BLOOD-DONATION-APP    
│   ...
└───assets
│   │   images
│   └───localization
│       │   app_de.arb
│       │   app_en.arb
│       │   ...
...  
```

</td>
<td>

**app_de.arb**

```dart

{
  "appTitle" : "UKM Blutspende-App",
  "@appTitle": {
    "description": "The title of the application"
  },

  "name": "Name",
  "yourName": "Ihr Name",
  "birthday": "Geburtsdatum",
  "yourBirthday": "Ihr Geburtsdatum",
  ...
}

```

**app_en.arb**

```dart

{
  "appTitle" : "UKM Blood Donation App",
  "@appTitle": {
    "description": "The title of the application"
  },

  "name": "Name",
  "yourName": "Your name",
  "birthday": "Birthday",
  "yourBirthday": "Your date of birth",
  ...
}

```

</td>
</tr>
</table>

Die Dateien enthalten dabei eine Map, die String zu String überführt. Zusätzlich kann, wie man bei der Variable *appTitle* sieht, weitere Informationen, zu jeder einzelnen Variable zu geben, die bei der Programmierung der App helfen können.

Bei Benutzung in der Programmierumgebung, kann es hilfreich sein, sich die [Dokumentation](https://docs.flutter.dev/development/accessibility-and-localization/internationalization) von flutters Localization anzuschauen.

### 1.2 Bilder

In unserem Projekt wurden viele Bilder verwendet, die sich speziell auf unseren initialen Partner, das [UKM](https://www.ukm.de/) beziehen. Um die App und auch die Verwaltungsoberfläche an die Bedürfnisse und den Stil des eigenen Krankenhauses oder Blutspendeeinrichtung anzupassen, müssen einige Bilder bearbeitet werden. 

Diese können in dem Ordner ```blood-donation-app > assets > images``` bearbeitet werden. Am einfachsten ist es dabei, die Bilder unter demselben Namen zu speichern, aber es können selbstverständlich auch die Namen im Code bearbeitet werden, wenn dies gewünscht ist.

Nach dem Hinzufügen von Bildern, muss ```flutter pub get``` aufgerufen werden, damit die neuen Assets geladen werden. Falls neue Bilder hinzugefügt werden sollen, müssen diese in der *pubspec.yaml*-Datei registriert werden, worauf wieder ein Aufruf von ```flutter pub get``` folgen muss.

<table>
<tr>
<td>

**Path zu den Bild Dateien**

</td>
<td>

**beispielhafte Bild Dateien**

</td>
</tr>
<tr>
<td>

```
BLOOD-DONATION-APP    
│   ...
└───assets
│   │   ...
│   └───images
│       │   blood_drop.riv
│       │   entrance_panorama.jpg
│       │   logo_square.png
│       │   logo.png
│       │   ...
...  
```

</td>

<td>

**logo_square.png**



<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/main/assets/images/logo_square.png" width="300"/>

**logo.png**

<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/main/assets/images/logo.jpeg" width="300"/>

</td>
</tr>
</table>

### 1.3 Theme

Das Theme der App bestimmt den "Look and Feel" der App. Dieser ist aktuell sehr auf das [UKM](https://www.UKM.de) zugeschnitten und muss bei der Anpassung der App an die eigene Blutspendeanstalt angepasst werden.

**Beispielhaft: Theme-Datei**

<table>
<tr>
<td>

**Path zu der Theme Datei**

</td>
<td>

**Inhalt der Theme Datei**

</td>
</tr>
<tr>
<td>

```
BLOOD-DONATION-APP    
│   ...
└───lib
│   │   ...
│   └───misc
│       │   theme.dart
│       │   ...
...  
```

</td>
<td>

**theme.dart**

```dart

Color _primaryColor = const Color(0xff0b4874);
Color _accentLight = const Color(0xfff2f9fa); 
Color _accentDark = const Color(0xff5f7a8e);

final ThemeData lightTheme = ThemeData(
  primaryColor: _primaryColor,
...

```

</td>
</tr>
</table>

Im Folgenden ist ein Beispiel, was passiert, wenn man die *theme.dart* Datei an den eigenen "Look and Feel" anpasst.

<table>
<tr>
<td>

**Theme Datei**

</td>
<td>

**App**

</td>
</tr>
<tr>
<td>

```dart

Color _primaryColor = const Color(0xff0b4874);
Color _accentLight = const Color(0xfff2f9fa); 
Color _accentDark = const Color(0xff5f7a8e);

final ThemeData lightTheme = ThemeData(
  primaryColor: _primaryColor,
...

```

</td>
<td>

<img src="https://github.com/maxluetkemeyer/blood-donation-app/images/Screen_theme_before.png" width="200"/>

</td>
</tr>
<tr>
<td>

```dart

Color _primaryColor = Colors.redAccent;
Color _accentLight = Colors.black12;
Color _accentDark = const Color(0xff5f7a8e);

final ThemeData lightTheme = ThemeData(
  primaryColor: _primaryColor,
...

```

</td>
<td>

<img src="https://github.com/maxluetkemeyer/blood-donation-app/images/Screen_theme_after.png" width="200"/>

</td>
</tr>
</table>

---

## 2. Admin-Frontend

Das Admin-Frontend bildet neben dem User-Frontend unsere App, aus der Sicht der tatsächlichen Nutzer. Dabei stellt die Verwaltungsoberfläche das Interface dar, welches Mitarbeiter benutzen, um Termine freizuschalten, Termine zu akzeptieren und die App selbst zu editieren. Wie die Verwaltungsoberfläche funktioniert, wird im <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch-Benutzeranleitung-Admininterface">Handbuch: Benutzeranleitung Verwaltungsobefläche</a> erklärt.

### 2.1 Settings

<img src="https://github.com/maxluetkemeyer/blood-donation-app/images/Settings_overview.png" width="300"/>

Die "Settings" in der Verwaltungsoberfläche ermöglichen es, mobil und reibungslos neue FAQ- und Spenderfragen zu der App hinzuzufügen. Wie dies genau funktioniert, wird im Folgenden erklärt.

**TODO: Screenshots zu dem Faq und den Donation Questions**

- Was kann darin eingestellt werden?

#### 2.1.1 FAQ

**TODO: Zwei Screenshots (App und Admin) und kurze Erklärung**

- Guide durch den Faq Editor und Implikation auf Handy
  - Viele Screenshots, wenig Text -> Rote Kreise und Gifs

#### 2.1.2 Donation Questions

**TODO: Zwei Screenshots (App und Admin) und kurze Erklärung**

- Guide durch den Donation Editor und Implikation auf Handy
  - Viele Screenshots, wenig Text -> Rote Kreise und Gifs

### 2.2 Localization


Auch in der Verwaltungsoberfläche erlaubt es Localization uns, das Interface in mehrere Sprachen zu übersetzen. Für die Verwaltungsoberfläche ist aktuell nur eine Sprache implementiert, diese ist Englisch. Dabei handelt es sich um die Standard-Sprache in flutters Localization-Package. Wie man neue Sprachpakete hinzufügt oder bereits vorhandene editiert, [siehe oben](#11-localization).

<table>
<tr>
<td>

**Path zu den Localization Datei**

</td>
<td>

**Inhalt der Localization Datei**

</td>
</tr>
<tr>
<td>

```
BLOOD-DONATION-APP    
│   ...
└───assets
│   │   images
│   └───localization
│       │   app_en.arb
│       │   ...
...  
```

</td>
<td>

**app_en.arb**

```dart

{
  "appTitle" : "Blood Donation Admin Interface",
  "@appTitle": {
    "description": "The title of the application"
  },

  "saveChanges": "Save changes",
  "request": "Request",
  "created": "Created",
  "status": "Status",
  ...
}

```

</td>
</tr>
</table>

### 2.3 Theme

Wie auch in der [App](#13-theme), hat auch die Verwaltungsoberfläche eine Theme Datei, in welcher der "Look and Feel" der Applikation definiert wird. Wenn dieser geändert werden soll, sollte wie auch bei der [App](#13-theme) Verfahren werden.

<table>
<tr>
<td>

**Path zu der Theme Datei**

</td>
<td>

**Inhalt der Theme Datei**

</td>
</tr>
<tr>
<td>

```
BLOOD-DONATION-APP    
│   ...
└───lib
│   │   ...
│   └───misc
│       │   theme.dart
│       │   ...
...  
```

</td>
<td>

##### theme.dart

```dart

const Color _primaryColor = Color.fromRGBO(11, 72, 116, 1);

ThemeData lightTheme = ThemeData(
  scaffoldBackgroundColor: const Color.fromARGB(255, 242, 242, 247),
  primarySwatch: createMaterialColor(_primaryColor),
  appBarTheme: const AppBarTheme(
    backgroundColor: Colors.white,
    foregroundColor: _primaryColor,
  ),
);
...

```

</td>
</tr>
</table>