# Mobile.UP-Wiki

Dieses Wiki erklärt die Funktionen der Anwendung und wie diese weiterentwickelt werden kann.

## Funktionsübersicht

Es folgt eine Übersicht der Funktionen der Anwendung:

| Funktion                        | Page              | Evtl. genutzte Schnittstelle |
| ------------------------------- | ----------------- | ---------------------------- |
| HomePage                        | HomePage          | -                            |
| Neuigkeiten und Veranstaltungen | NewsPage          | events- & newsAPI (RSS-Feed) |
| Vorlesungsverzeichnis           | LecturesPage      | pulsAPI                      |
| Leistungsübersicht              | GradesPage        | pulsAPI                      |
| Lagepläne                       | CampusMapPage     | Leaflet, mapsAPI (JSON-File) |
| Raumbelegung                    | RoomPlanPage      | roomsAPI                     |
| Öffnungszeiten                  | OpeningsHoursPage | openingsAPI                  |
| Bus & Bahn                      | TransportPage     | transportAPI (VBB)           |
| Mensen & Speisepläne            | MensaPage         | mensaAPI                     |
| Personensuche                   | PersonSearchPage  | personsAPI                   |
| Notrufnummern                   | EmergencyPage     | emergencyAPI (JSON-File)     |
| Bibliothekssuche                | LibraryPage       | SRU, DAIA                    |
| Authentifizierung               | LoginPage         | Moodle-Webservice            |
| Feedback                        | FeedbackPage      | loggingAPI                   |
| Stundenplan                     | TimetablePage     | pulsAPI                      |
| Einstellungen                   | SettingsPage      | -                            |
| Impressum                       | ImpressumPage     | -                            |
| Moodle                          | -                 | Seitenverlinkung             |
| Hochschulsport                  | -                 | Seitenverlinkung             |

## Wie die Anwendung funktioniert

Den Einstiegspunkt der Anwendung stellt die Datei [`app-component.ts`](https://github.com/University-of-Potsdam-MM/Mobile.UP/blob/master/src/app/app.component.ts)
dar. Diese richtet beim Start der Anwendung diverse Hintergrunddienste (Session, Lokalisierung, Speicher, etc.)
ein und bereitet diese für die Benutzung vor. Nach Abschluss dieser Vorbereitungen wird der Splashscreen beendet.
Diese Komponente stellt das Menü der Anwendung dar und übernimmt letztendlich auch die Navigation durch die verschiedenen
Pages.

Zum Start der App wird per Standard die [`HomePage`](https://github.com/University-of-Potsdam-MM/Mobile.UP/tree/master/src/app/pages/home) dargestellt, welche eine Liste von verfügbaren Pages enthält und somit
für den Benutzer den Startpunkt darstellt. Die `HomePage` erlaubt es, bestimmte Pages zu favorisieren sodass diese im
"Favoritenbereich" ganz oben angeheftet werden. Diese Favoriten können außerdem selbst per Drag-And-Drop angeordnet werden.

Die Pages, welche in der `HomePage` gelistet werden, entnimmt die Anwendung letztendlich der Datei 
[`config.json`](https://github.com/University-of-Potsdam-MM/Mobile.UP/blob/master/src/assets/config.json).
Diese Datei enthält im Element `"modules"` die Liste von Pages, die in der `HomePage` verfügbar sein sollen. Dabei kann
zum einen auf eine vorhandene Komponente verwiesen oder auch eine Verlinkung auf eine externe Seite angelegt werden.

## Entwicklung

Die Entwicklung der Anwendung wird auf [dieser Seite](https://github.com/University-of-Potsdam-MM/UP.App/wiki/Entwicklung) genauer erklärt.
