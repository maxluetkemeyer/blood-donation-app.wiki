# App-Konfiguration
___
TODO: Einleitung
- Einleitung in Wiki Abschnitt
  - Was wird erklärt
  - Möglichkeiten
  - Notwendige Bedingungen - verweis auf installationsguides von Admin, App und Backend

## Inhaltsverzeichnis

- [App-Konfiguration](#app-konfiguration)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. User-Frontend](#1-user-frontend)
    - [1.1 Localization](#11-localization)
      - [Neue Sprachen hinzufügen](#neue-sprachen-hinzufügen)
      - [Neue Inhalte in vorhandenen Dateien](#neue-inhalte-in-vorhandenen-dateien)
      - [Beispielhaft: Localization](#beispielhaft-localization)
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

Das User-Frontend bildet neben dem Admin-Frontend unsere App aus der Sicht der tatsächlichen Nutzer. Dabei stellt das User-Frontend die App dar, die der Nutzer tatsächlich benutzt, um einen Termin zu buchen. Wie diese App funktioniert, wird im <a href="https://github.com/maxluetkemeyer/blood-donation-app/wiki/Handbuch-Benutzeranleitung-App">Handbuch: Benutzeranleitung-App</a> erklärt.

### 1.1 Localization

Localization erlaubt es uns, unsere App in mehreren Sprachen anzubieten, ohne jedes mal die eingestellte Sprache prüfen zu müssen. Im Hintergrund wird die Einstellungssprache des Gerätes herausgefunden, und dann wird in den dem entsprechenden Dateien nach dem eingestellten Begriff oder wortlaut gesucht.

Diese Dateien können bearbeitet und erweitert werden. Wie das funktioniert, wird im Anschluss erklärt.

#### Neue Sprachen hinzufügen

Um neue Sprachen hinzuzufügen, muss die Datei kopiert werden und die Textfelder müssen bearbeitet werden. Dabei wird eine Fehlermeldung auftreten, die über zwei Schritte entfernt wird.

Zunächst müssen alle Pakete neu geladen werden mit ```flutter pub get```, oder die *pubspec.yaml* Datei muss in VSCode gespeichert werden, was den selben Efekt hat.

Damit VSCode's [interner linter](TODO:) mit dieser neuen Datei arbeiten kann, muss das Fenster einmal geschlossen werden. Wenn man nun das Fenster wieder öffnet, kann die neue Sprache problemlos eingesetzt werden.

#### Neue Inhalte in vorhandenen Dateien

Falls man neue Wörter und Sätze zu dem Programm hinzufügen möchte, wegen neuen Features oder aus anderen Gründen, muss diese Editierung in allen *.arb* Dokumenten statt finden. Sonst betitelt flutter diese Änderungen als fehlerhaft und kompiliert nicht.

Wenn man bei allen Dokumenten die neuen Inhalte hinzugefügt wurden, dann wird genauso verfahren, wie bei dem [Hinzufügen einer neuen Sprache](#neue-sprachen-hinzufügen)

#### Beispielhaft: Localization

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

Die Dateien enthalten dabei eine Map, die String zu String überführt. Zusätzlich kann, wie man bei der Variable *appTitle* sieht, weitere Informationen, zu jedem einzelnen Variable zu geben, die bei der Programmierung der App helfen können.

Bei Benutzung in der Programmierumgebung, kann es hilfbar sein, sich die [Dokumentation](https://docs.flutter.dev/development/accessibility-and-localization/internationalization) von flutters Localization anzuschauen.

### 1.2 Bilder

In unserem Projekt wurden viele Bilder verwendet, die sich speziell auf unseren initialen Partner, das [UKM](https://www.ukm.de/) beziehen. Um die App und auch das Admin Interface an die Bedürfnisse und den Stil des eigenen Krankenhauses oder Blutspendeeinrichtung anzupassen, müssen einige Bilder bearbeitet werden. 

Diese können in dem Ordner ```blood-donation-app > assets > images``` bearbeitet werden. Am einfachsten ist es dabei, die Bilder unter dem selben Namen zu speichern, aber es können selbstverständlich auch die Namen im Code bearbeitet werden, wenn dies gewünscht ist.

Nach dem Hinzufügen von Bildern, muss ```flutter pub get``` aufgerufen werden, damit die neuen assets geladen werden. Falls neue Bilder hinzugefügt werden sollen, müssen diese in der *pubspec.yaml*-Datei registriert werden, worauf wieder ein Aufruf von ```flutter pub get``` folgen muss.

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

**TODO: Screenshot aus App mit Veränderung**

### 1.3 Theme

**TODO: Erklärung**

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

**TODO: Theme Unterschied zwischen Farbenwahl**

---

## 2. Admin-Frontend

- Kurzer Hinweis auf Benutzeranleitung Admininterface und aktueller Screenshot

**TODO: Einleitung, wo genutzt und wie genutzt**

### 2.1 Settings

**TODO: Screenshots zu den Settings**

- Wo findet man die Settings?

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


Auch im Admin Interface erlaubt es Localization uns uns, das Interface in mehrere Sprachen zu übersetzen. Für das Admin Interface ist aktuell nur eine Sprache implementiert, diese ist Englisch. Dabei handelt es sich um die Standard-Sprache in flutters Localization-Package. Wie man neue Sprachpakete hinzufügt oder bereits vorhandene editiert, [siehe oben](#11-localization).

**TODO: Erklärung**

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

- Erklärung der Files

### 2.3 Theme

**TODO: Erklärung**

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

**TODO: Theme Unterschied zwischen Farbenwahl**