# Mobile.UP-Wiki

Dieses Wiki erklärt die Funktionen der Anwendung und wie diese weiterentwickelt werden kann.

## Funktionsübersicht

Es folgt eine Übersicht der Funktionen der Anwendung:

| Funktion                        | Page              | Evtl. genutzte Schnittstelle |
| ------------------------------- | ----------------- | ---------------------------- |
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

## Entwicklung

Die Entwicklung der Anwendung wird auf [dieser Seite](https://github.com/University-of-Potsdam-MM/UP.App/wiki/Entwicklung) genauer erklärt.
