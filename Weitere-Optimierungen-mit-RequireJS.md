# Weitere Optimierungen mit RequireJS

## View-Templates beim Optimize-Schritt mitladen
* RequireJS bietet die Option [Text File Dependency](http://requirejs.org/docs/api.html#text) an. Damit werden Textdateien über RequireJS geladen
* Das zugehörige Plugin findet sich unter https://github.com/requirejs/text
* Der Optimizer beachtet und verarbeitet diese Textdateien (ausprobieren, um sicher zu sein!)