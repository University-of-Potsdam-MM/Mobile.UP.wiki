Es wurde das Verhalten von App und Browser beim Öffnen eines externen Protokolles mit Hilfe einer externen App getestet. Dabei wurde eine Telefonnummer mit tel:<Nummer> verwendet. Die verwendeten Methoden _blank, _system und location wurden dabei folgendermaßen definiert:

```JavaScript
openBlank: function(ev) {
	window.open("tel:030123456", "_blank");
	ev.preventDefault();
},
openSystem: function(ev) {
	window.open("tel:030123456", "_system");
	ev.preventDefault();
},
openLocation: function(ev) {
	window.location.href = "tel:030123456";
	ev.preventDefault();
},
```

## Ergebnis:

|        |S4-App|S3-mini-App|iPhone-App|S3-mini-Browser / S4-Browser|iPhone-Browser|Desktop-Browser|
|--------|------|-----------|----------|----------------------------|--------------|---------------|
|_blank  |2, 3  |2, 3       |1, 3      |2                           |1             |2, 3           |
|_system |1     |1          |2         |2                           |1             |2, 3           |
|location|4     |4          |1         |2                           |1             |2              |

### Legende:

1. Auswahl der Systemapp
2. Start einer Systemapp
3. Leeres Browser-Fenster im Hintergrund
4. Keine Reaktion