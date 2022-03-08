# App-Konfiguration
___

- Einleitung in Wiki Abschnitt
  - Was wird erklärt
  - Möglichkeiten
  - Notwendige Bedingungen - verweis auf installationsguides von Admin, App und Backend

## Inhaltsverzeichnis

- [App-Konfiguration](#app-konfiguration)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. User-Frontend](#1-user-frontend)
    - [1.1 Localization](#11-localization)
        - [app_de.arb](#app_dearb)
        - [app_en.arb](#app_enarb)
    - [1.2 Bilder](#12-bilder)
      - [logo_square.png](#logo_squarepng)
      - [logo.png](#logopng)
    - [1.3 Theme](#13-theme)
        - [theme.dart](#themedart)
  - [2. Admin-Frontend](#2-admin-frontend)
    - [2.1 Settings](#21-settings)
      - [2.1.1 FAQ](#211-faq)
      - [2.1.2 Donation Questions](#212-donation-questions)
    - [2.2 Localization](#22-localization)
        - [app_en.arb](#app_enarb-1)
    - [2.3 Theme](#23-theme)
        - [theme.dart](#themedart-1)

## 1. User-Frontend

- Kurzer Verweis Benutzeranleitung App und aktueller Screenshot

**TODO: Einleitung, wo genutzt und wie genutzt**

### 1.1 Localization

Localization erlaubt es uns, unsere App in mehreren Sprachen anzubieten, ohne jedes mal die eingestellte Sprache prüfen zu müssen. Im Hintergrund wird die Einstellungssprache des Gerätes gesucht und dann wird in den dem entsprechenden Dateien nach dem eingestellten Begriff oder wortlaut gesucht.

**TODO: Erklärung**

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

##### app_de.arb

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

##### app_en.arb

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

- Erklärung der Files

### 1.2 Bilder

**TODO: Bilder Erklärung**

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
│       │   block_screen_design_mock.png
│       │   entrance_panorama.jpg
│       │   home_screen_design_mock.png
│       │   logo_square.png
│       │   logo.png
│       │   ...
...  
```

</td>

<td>

#### logo_square.png



<img src="https://github.com/maxluetkemeyer/blood-donation-app/blob/main/assets/images/logo_square.png" width="300"/>

#### logo.png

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

##### theme.dart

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


Auch im Admin Interface erlaubt es Localization uns uns, das Interface in mehrere Sprachen zu übersetzen. [s.o.](#11-localization)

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

##### app_en.arb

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