# Architektur der App

## Inhaltsverzeichnis

- [Architektur der App](#architektur-der-app)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1. Ordnerstruktur](#1-ordnerstruktur)
    - [Flutter](#flutter)
    - [Platform](#platform)
    - [Sonstiges](#sonstiges)
  - [2. Features](#2-features)
    - [Feature `booking`](#feature-booking)
    - [Feature `faq`](#feature-faq)
    - [Feature `home`](#feature-home)
    - [Feature `imprint`](#feature-imprint)
    - [Feature `location`](#feature-location)
    - [Feature `onboarding`](#feature-onboarding)
    - [Feature `user_data`](#feature-user_data)
  - [3. Datenebene](#3-datenebene)

## 1. Ordnerstruktur

### Flutter

| Ordner | Verwendung |
| ----------- | ----------- |
| lib | Der Haupt Programmier Ordner mit dem Dart Code für die App |
| assets | Medien und Sprach Dateien |
| test | Unit & Widget Tests |
| integration_test | Integration Tests |
| pubspec.yaml | Flutter Projekt Einstellungen und Dependencies |
| analysis_options.yaml | Angepasste Flutter Linter Konfiguration |

### Platform

| Ordner | Verwendung |
| ----------- | ----------- |
| android | Das integrierte Android App Projekt |
| ios | Das integrierte iOS App Projekt |


### Sonstiges

| Ordner | Verwendung |
| ----------- | ----------- |
| .github | Konfiguration unsere CI Workflows mit GitHub Actions. |
| .vscode | Projekteinstellung für Visual Studio Code für ein einheitliches Layout. |
| documentation | Assets für das Wiki des Projektes |

## 2. Features

Der Einstiegspunkt der Software ist in `main.dart`. Von hier aus baut sich die Flutter App auf. Die verschiedenen Features wurden jeweils in einem eigenen Ordner organisiert. Über Services wird die Datenebene von der GUI getrennt. 

### Feature `booking`

Hier sind alle Dateien für den Termin Tab und den Buchungsprozess zu finden. Das Feature ist dabei unterteilt in Prozessbezogenes und Tab bezogenes.

Der Prozess besteht grundlegend aus 4 Teilen.<br>
Auswahl des Tages -> Auswahl der Zeit -> Beantwortung der Spendetauglichkeit -> Datenübersicht<br>
Zusätzlich gibt es noch einen "Schritt 0", der beim ersten Prozessdurchlauf stattfindet, wo das Alter des Users abgefragt wird. Die `booprocess_view` verwaltet hierbei den mitlaufenden Stepper und stellt den aktuellen Content bereit. Der genaue Aufbau der einzelnen Prozessteile kann so ausgelagert werden.

Im Ordner status_view sind die verschiedenen Zustände des Termin-Tabs definiert. Es gibt den `default_status`, der standardmäßig angezeigt wird, um zum Buchungsprozess zu gelangen und es gibt den `booked_status`, welcher angezeigt wird, wenn ein gebuchter Termin vorliegt.

### Feature `faq`

Dateien für den Tab FAQ. Durch einen FutureBuilder werden die aktuellen FAQ Fragen vom Server geladen und anschließend in einem Expansionpanel angezeigt. Das Design des Panels ist in einer eigenen Klasse definiert, da es kein Widget ist.

### Feature `home`

Dateien für den Tab Home. Hier wird das Plugin CarouselSlider verwendet, um eine automatisch durchlaufende Galerie anzuzeigen. Die Galerie besteht einerseits aus einer statischen Seite von `home_static.dart` und aus verschiedensten `PersonWidgets`, die immer eine Person mit passendem Zitat anzeigen.

### Feature `imprint`

Hier ist das Impressum beschrieben, was über das Punktmenü in der App Bar erreichbar ist. Das Impressum lässt sich über die Sprachdateien verändern und besteht vereinfacht aus verschiedenen Texten, die in einer ListView organisiert sind. 

### Feature `location`

Dateien für den Tab Karte. Das Widget ist in drei Teile aufgeteilt. Die 360° Anzeige ist im Widget MyPanorama definiert. Zusätzlich zu dem Bild wird noch ein Icon angezeigt und die Vollbildfunktion bereitgestellt. Hierfür wird das Plugin panorama verwendet. Das Plugin ist zum Stand der Entwicklung das einzige, was diese Funktionalität bereitstellt - es ist jedoch nicht ganz fehlerfrei. Zum einen hat es einen hohen Memory verbrauch, in der iOS Implementation und zum anderen wird manchmal das Bild nicht richtig geladen und es wird nur ein grauer Container angezeigt.<br>
Weiter gibt es die Auflistung der wichtigsten Kontaktinformation des Blutspendeunternehmens, welche über das Plugin `url_launcher` klickbar sind.<br>
Zum Schluss wird eine OpenStreetMap angezeigt, welche über die Umgebungsvariablen konfigurierbar ist. Auch gibt es eine Vollbildfunktion, wie schon bei der 360° Anzeige.

### Feature `onboarding`

Beim erstmaligen Nutzen der App wird dem User ein Onboarding angezeigt. In der App ist dies über das Plugin `introduction_screen` gelöst. Dem Plugin Widget werden dann vier verschiedene `PageViewModels` übergeben. Anhand des Zählers `_inputPage` in `onboarding_view.dart` wird die Kommunikation mit einer Rive StateMachine gewährleistet. Es wurde eine Rive Animation eines Bluttropfens erstellt, wessen StateMachine als Input eine Zahl erwartet.

### Feature `user_data`

Über die AppBar lassen sich der Nutzerdaten anzeigen. Das Widget ist aufgeteilt in verschiedene Inputfelder, die die Nutzerdaten verwalten und in ein Kalenderwidget, welches den letzten Blutspendetermin anzeigt. Im Ordner `fields` sind verschiedene `CupterinoFromRows` beschrieben, um die Organisation ihrer `TextEditingController` zu vereinfachen und zu modularisieren. Diese Felder werden auch in dem letzten Schritt des Buchungsprozesses verwendet, da hier die Anforderungen die gleichen sind.

## 3. Datenebene

Im Ordner `models` sind alle Modelle, wie sie auch im Backend definiert sind. So ist das Kodieren und Dekodieren klar definiert. Diese werden dann in verschiedenen Services verwaltet. Alle Services sind mit dem Singleton Pattern geschrieben, sodass von überall aus dem Programm drauf zugegriffen werden kann. 

Der `UserService` verwaltet alle Nutzerdaten. Über das Plugin `shared_preferences` wird ein persistenter Speicher verwaltet, welcher beim Start des Services automatisch ausgelesen wird. Über spezielle Setter wird dieser Speicher aktuell gehalten. 

Der `FaqService` ist dann die Schnittstelle für die FAQ. Dieser muss jedoch erst mit Daten von dem `BackendService` gefüllt werden. Über den Services lassen sich die passenden Übersetzungen extrahieren und alle genutzten Sprachen im Backend abrufen. Damit nicht bei jedem Aufruf der FAQ alle Daten neu geladen werden müssen, wird hier zusätzlich ein Cache Datum verwaltet. 

Der `BookingService` kümmert sich um den Buchungsprozess, "Post-Process" Aufgaben, also den gebuchten Termin und die `DonationQuestions`. Über den persistenten Speicher kann der gebuchte Termin dann auch später beim erneutem Öffnen der App abgerufen werden.

Im Ordner background sind die Hintergrundaufgaben und der `NotificationService` untergebracht. Die Benachrichtigungen werden über das Plugin "flutter_local_notifications" organisiert, um für Android und iOS eine einfache Abstraktion zu erhalten. Die Hintergrundaufgaben wurden mit dem Plugin "background_fetch" realisiert.

Der `BackendService` steuert die Kommunikation mit dem Backend. Der Service stellt Methoden für GET und POST Anfragen bereit und generiert eine spezielle Signatur für die API. Die wirklichen HTTP Anfragen sind im Ordner requests zu finden. Sie sind immer gleichartig aufgebaut und können über die strikten Datenmodelle leicht kodieren und dekodieren.

Etwas spezieller ist der `ProviderService`. Mithilfe von Providern kann man in Flutter Widgets neu laden. Provider sind eine Implementation des Observer/Listener Patterns. Mit ihnen kann über verschiedene Widgets hinweg ein globaler Zustand verwaltet werden. Bei der  Komplexität der App wird jedoch der Zustand über Services, Modelle und das Backend verwaltet. Um jedoch nicht das Pattern neu zu schreiben, wird das Plugin Riverpod verwendet, um die Provider Implementation von Flutter zu nutzen, jedoch auch mit der Möglichkeit außerhalb des Widget Trees (also von den Services) auf die Provider zuzugreifen. Wenn ein Widget auf Änderungen eines Providers lauscht, wird es dann automatisch neu geladen.