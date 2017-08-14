# Hilfreiche Tools
- https://jsonformatter.org/
- http://geojsonlint.com/
- https://www.doogal.co.uk/polylines.php


# Google Maps JavaScript API Version 3


### Version 3: Die Lösung für Kartenanwendungen für den Desktop und für Mobilgeräte

**Hinweis**: Das Google Maps JavaScript API Version 3 ist derzeit das offizielle JavaScript API. Version 2 dieses APIs wird entsprechend unseren Auslaufrichtlinien offiziell nicht mehr unterstützt. Wir empfehlen Ihnen, Ihren Code zu dieser kürzlich aktualisierten und verbesserten Version zu migrieren.

Das Google Maps JavaScript API ermöglicht Ihnen die Einbettung von Google Maps in Ihre Webseiten. Version 3 dieses APIs ist speziell auf höhere Geschwindigkeit und Mobilgeräte sowie auf traditionelle Browser-Anwendungen für den Desktop ausgerichtet.

Das API bietet eine Reihe von Hilfsprogrammen, mit denen Sie über verschiedene Dienste Karten bearbeiten, wie auf der [Google Maps](http://maps.google.com) Website, und Inhalte zu Karten hinzufügen und so stabile Kartenanwendungen auf Ihrer Website erstellen können.

Das Google Maps JavaScript API Version 3 ist ein kostenloser Dienst und für alle Websites verfügbar, die für Besucher kostenlos sind. Weitere Informationen finden Sie in den [Nutzungsbedingungen](https://developers.google.com/maps/terms?hl=de).


### Nützliches

**Wie stelle ich Kartenanwendungen auf Mobilgeräten bereit?** 

Das [Google Maps JavaScript API Version 3](https://developers.google.com/maps/documentation/javascript/?hl=de) wurde für Mobilgeräte entwickelt. Es ist für Browser-Anwendungen geeignet, die sowohl für einen Desktop als auch für Geräte ausgelegt sind, deren Webbrowser über eine komplette JavaScript-Implementierung verfügt, z. B. das Apple iPhone.

Bei Anwendungen, die für Geräte ausgelegt sind, die das JavaScript API nicht verwenden können, stellt das [Static Maps API](https://developers.google.com/maps/documentation/staticmaps/?hl=de) Kartenbilder im GIF-, JPG- oder PNG-Format bereit, einschließlich Markierungen und Polylinien. Wenn das Static Maps API außerhalb von browserbasierten Anwendungen genutzt wird, muss das Kartenbild mit Google Maps verknüpft sein.
 
Verwenden Sie zum Einbetten von Karten in eine Android-Anwendung die [Externe Google Maps-Bibliothek für Android](https://developers.google.com/maps/documentation/android/?hl=de).

Verwenden Sie zu Einbetten von Karten in eine native iPhone-Anwendung das [Apple iPhone Map Kit-Framework](https://developer.apple.com/library/ios/documentation/MapKit/Reference/MapKit_Framework_Reference/index.html). 

**Beispiel ansehen (map-simple.html)**

Auch für dieses einfache Beispiel müssen einige Dinge beachtet werden:
1. Wir deklarieren die Anwendung mithilfe der Deklaration `<!DOCTYPE html>` als HTML5.
2. Wir binden das Google Maps JavaScript API mithilfe eines `script`-Tag ein.
3. Wir erstellen ein `div`-Element namens "_map_canvas_", in das die Karte eingebettet wird.
4. Wir erstellen ein JavaScript-Objektliteral, das eine Reihe von Karteneigenschaften aufnehmen kann.
5. Wir schreiben eine JavaScript-Funktion, um ein Kartenobjekt zu erstellen.
6. Wir initialisieren das Kartenobjekt über das Ereignis `onload` des Tags `body`.


# Mit Google-Maps eigene Karten erstellen: So geht’s

Mit Google Maps können Sie nicht nur weltweites Kartenmaterial nutzen, sondern auch eigene Karten selbst erstellen. Wir zeigen Ihnen anhand einer kleinen Fahrradroute wie dies funktioniert.


### Erste Schritte: Eigene Karte mit Google Maps erstellen

![](http://praxistipps.s3.amazonaws.com/google-maps-eigene-karte-erstellen_529f38f8.png)

Da sich das neue Tool zum Karten erstellen, die "Maps Engine Lite", noch in der Beta-Phase befindet und nicht alle Nutzer Zugang zu diesem haben, nutzen wir in dieser Anleitung die klassische Methode. Damit Sie den Dienst überhaupt nutzen können, benötigen Sie ein Google-Konto. Wie Sie eines eröffnen, lesen Sie in diesem [Praxistipp](http://praxistipps.chip.de/google-konto-erstellen-eine-anleitung_7978).

* Öffnen Sie die Website von Google Maps.
* Oben links sehen Sie nun den Button "Meine Orte". Wählen Sie diesen aus, erscheint ein roter Button mit der Aufschrift "Karte erstellen".
* Nutzen Sie die neue Version von Google Maps, klicken Sie unter dem roten Button auf den Link "oder mit der klassischen Version von Meine Karten erstellen".
* Geben Sie der Karte nun einen Titel und eine kurze Beschreibung. Wählen Sie aus, ob die Karte "öffentlich" zugänglich sein oder "nicht gelistet" werden soll.
* Klicken Sie oben auf den Button "Speichern".
* Geben Sie oben in der Suchzeile eine Adresse oder einen Ort ein, dessen Kartenausschnitt Sie bearbeiten möchten. Haben Sie den gewünschten Ort gefunden, kann es auch schon los gehen


### Google Maps: Punkte auf eigener Karte markieren

![](http://praxistipps.s3.amazonaws.com/punkte-auf-der-karte-markieren_529f38f8.png)

Unter der Suchzeile sehen Sie drei Symbole. Mit dem ersten können Sie sich wie üblich auf der Karte bewegen. Die Funktion des zweiten Symbols, erklären wir Ihnen in diesem Absatz. 
* Dieses blaue Symbol steht für eine Ortsmarke. Wählen Sie so eine aus und platzieren Sie diese auf einem gewünschten Ort auf der Karte.
* Es öffnet sich ein kleines Fenster, in dem Sie nun einen Titel und eine Beschreibung hinterlassen können. Auf unserer Route haben wir erst einmal den Startpunkt somit markiert.
* Klicken Sie oben rechts auf das Symbol der Ortsmarke, können Sie diese ändern. Hier stehen Ihnen diverse Symbole zur Auswahl. Alternativ können Sie auch die URL eines Bildes angeben, um Ihr eigenes Icon zu erstellen.
* Klicken Sie anschließend unten rechts auf den Button "OK", um die Ortsmarke zu speichern. Dieses Vorgehen können Sie nun für beliebig viele weitere Punkte wiederholen.


### Linien und Routen zeichnen

![](http://praxistipps.s3.amazonaws.com/flaeche-auf-der-karte-markieren_529f38f8.png)

Über die dritte Funktion lassen sich Straßen markieren, Linien zeichnen und ganze Flächen markieren. 
* Klicken Sie auf den Button mit der Linie und klicken Sie anschließend auf den kleinen Pfeil auf dem Button. Hier können Sie nun zwischen den Optionen "Linie zeichnen", "Linie entlang von Straßen zeichnen" und "Form zeichnen". 
* Linie entlang von Straßen zeichnen: Mittels dieser Funktion lassen sich einzelne Routen einzeichnen. Klicken Sie erst auf den Startpunkt und fahren Sie mit der Maus die Straße entlang. Die Linie wird so lange weitergeführt bis Sie wieder auf eine Straße klicken. Dies ist spätestens nach einer Abzweigung notwendig.
* Linie zeichnen: Wählen Sie diese Option aus, können Sie kreuz und quer über die Karte Linien zeichnen. Dies ist besonders nützlich, wenn Sie unbekannte Wege oder Waldpfade einzeichnen wollen.
Form zeichnen: Über diese Funktion können Sie ganze Flächen farblich markieren. Klicken Sie auf einen beliebigen Punkt und markieren Sie weitere bis sich die Form schließt.
* Ist eine Linie oder Form gezeichnet, können Sie wie bei den Punkten dem ganzen einen Titel und eine Beschreibung beifügen. Ebenfalls können Sie die Farbe der Linie oder Fläche verändern.


### Selbst erstellte Karte teilen

![](http://praxistipps.s3.amazonaws.com/fertige-karte-teilen_529f38f8.png)

Haben Sie Ihre Karte fertig bearbeitet, können Sie diese mit Ihren Freunden oder Arbeitskollegen teilen.

* Auf der linken Seite finden Sie die Option "Freigeben". Hier können Sie mehrere E-Mail-Adressen eingeben und eine Nachricht für die eingeladenen Personen hinterlassen. Diese bekommen anschließend Ihre Nachricht und den Link für die Karte. Zusätzlich können Sie hier aktivieren, dass die eingeladenen Personen die Karte bearbeiten können.
* Alternativ können Sie auf das Symbol neben dem Drucker klicken (siehe Bild). Hier erhalten Sie die URL für die Karte, die Sie nun selbst veröffentlichen oder verschicken können.


## Ein Beispielfile

finden Sie [hier](https://github.com/University-of-Potsdam-MM/UP.App/blob/master/doku/map_UP-Griebnitzsee.xml)