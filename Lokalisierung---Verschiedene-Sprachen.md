# Lokalisierung / Verschiedene Sprachen

Die App soll die Sprachen Deutsch und Englisch unterstützen. Dazu wäre es praktisch, die verwendeten Templates direkt übersetzen zu können.

## i18n und Backbone Templates
* http://stackoverflow.com/questions/12813333/localizing-templates-using-require-js-backbone-and-underscore
* Verwendet https://github.com/ggozad/underi18n zur Übersetzung von vordefinierten Strings, die wir dann als übersetzbar in unseren Templates markieren müssten

## RequireJS
* RequireJS bietet ein [http://requirejs.org/docs/api.html#i18n](i18n-Plugin)

## Moodle Mobile lang
* https://github.com/moodlehq/moodlemobile/blob/master/lib/mm.lang.js
* Im Template wird ein String über `<h2><%= MM.lang.s("grades") %></h2>` abgerufen