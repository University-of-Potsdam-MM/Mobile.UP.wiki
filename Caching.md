Optionen: default bedeutet
```
cache: true, expires: false, prefill: true, prefillExpires: 5m
```

| Funktion              | Daten                  | Optionen                             |
|-----------------------|------------------------|--------------------------------------|
| Kalender-Export       | CourseList             | default                              |
| Kalender              | CourseList             | default                              |
| Events                | app.models.Event       | cache: true, expires: 1h             |
| Events                | app.models.Place       | cache: true, expires: 1h             |
| Events                | app.models.Events      | cache: true, expires: 1h             |
| Leistungsübersicht    | StudentDetails         | default                              |
| Leistungsübersicht    | Grades                 | default                              |
| Vorlesungsverzeichnis | VvzCourseContent       | default                              |
| Vorlesungsverzeichnis | VvzCollection          | default                              |
| Mensa                 | Menu                   | default                              |
| News                  | app.models.NewsEntry   | cache: true, expires: 1h             |
| News                  | app.models.NewsSource  | cache: true, expires: 1h             |
| News                  | app.models.News        | cache: true, expires: 1h             |
| Öffnungszeiten        | Openings               | default                              |
| Personensuche         | PersonList             | default, expires: 1h, prefill: false |
| Raumsuche             | RoomDetailsCollections | defaults                             |
| Raumsuche             | RoomsCollection        | defaults                             |
