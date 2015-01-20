Welcome to the UP.App wiki!

# Meilensteine

https://github.com/University-of-Potsdam-MM/UP.App/issues?q=milestone%3A%22Version+1.0%22

## Versionen

Release Version WiSe 14/15: **3.0**

Release Version SoSe 15: **3.1**

# Funktionsübersicht:

| Funktion        | Status | Schnittstelle |
| ------------- |-------------|-------------|
| Neuigkeiten | in Entwicklung | RSS |
| Veranstaltungen | in Entwicklung | RSS |
| Vorlesungsverzeichnis | fertiggestellt | pulsAPI |
| Leistungsübersicht | fertiggestellt | pulsAPI |
| Moodle | fertiggestellt | Moodle-Webservice |
| Lagepläne | fertiggestellt | Google Maps |
| Raumbelegung | fertiggestellt | roomsAPI |
| Öffnungszeiten| fertiggestellt | JSON |
| Bus & Bahn | fertiggestellt | VBB |
| Mensen & Speisepläne | fertiggestellt | mensaAPI |
| Notrufnummern | fertiggestellt | JSON |
| Hochschulsport | fertiggestellt | Seitenverlinkung |
| [[Bibliothekssuche]] | fertiggestellt | SRU, DAIA |
| Impressum | fertiggestellt | - |
| Authentifzierung | fertiggestellt | Moodle-Webservice |


## Entwicklung

Bei der Entwicklung bietet es sich an CORS zu aktivieren.
```
The command line flag for Chrome is: --disable-web-security

This is how it works for me on OS X:

$ open -a '/Applications/Google Chrome.app' --args --disable-web-security
```
Alternativ hat sich das [CORS-Plugin für Chrome (https://chrome.google.com/webstore/detail/nlfbmbojpeacfghkpbjhddihlkkiljbi)](https://chrome.google.com/webstore/detail/nlfbmbojpeacfghkpbjhddihlkkiljbi) bewährt.
