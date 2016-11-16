## Erste Schritte

Zunächst muss sichergestellt werden, dass Apache sowie der Node Package Manager [npm](https://www.npmjs.com/package/npm) und [PhoneGap](http://phonegap.com/install/) installiert sind.

**Anmerkung**: unter OSX sollte die .App Extension entfernen werden damit das Verzeichnis als Verzeichnis und nicht als Applikation erkannt wird.

Im UP.App Verzeichniss run `mkdir .cordova`

Bei der Entwicklung im Browser bietet es sich an CORS zu aktivieren.
```
The command line flag for Chrome is: --disable-web-security

This is how it works for me on OS X:

$ open -a '/Applications/Google Chrome.app' --args --disable-web-security
```
Alternativ hat sich das [CORS-Plugin für Chrome (https://chrome.google.com/webstore/detail/nlfbmbojpeacfghkpbjhddihlkkiljbi)](https://chrome.google.com/webstore/detail/nlfbmbojpeacfghkpbjhddihlkkiljbi) bewährt.


### ios
```
sh script/fullbuild.sh ios build
```
Es wird eine Apple Developer ID benötigt um die Applikation auf einem Testgerät laufen zu lassen.

In Xcode kann das erstellte Projekt (unter _platforms > ios > Mobile.UP.xcodeproj_) jedoch einfach im Simulator ausgeführt werden.


### android

Möglicherweise müssen zuvor [ant](http://ant.apache.org/manual/install.html) und [android sdk](https://developer.android.com/sdk/installing/index.html) (target 23) installiert werden (unter OSX am einfachsten mit homebrew `brew install ant` und `brew install android-sdk`)

```
sh script/fullbuild.sh android
```

Soll die Applikation auf einem Gerät ausgeführt werden muss dieses vor dem fullbuild angeschlossen werden.
Ansonsten kann auch ein Android Virtual Device [avd](http://developer.android.com/tools/devices/managing-avds.html) erstellt werden.

Um die Javascript Console auf einem Gerät ansehen zu können:
```
sh script/debug-android.sh
```


## Entwicklung zur Releaseversion

Die Anleitung ist auf Cordova 6.4.0 und Windows 10 ausgelegt. Siehe auch http://www.adamwadeharris.com/sign-publish-phonegap-app-google-play-store-windows/
```
#
# 1. Keystore aus dem SVN laden
#
[...]/GoesslerApp/up-release-key.keystore
Passwort bei Alex oder Hendrik erfragen
#
# 2. In der Datei platforms/release-signing.properties den key.store anpassen
#
key.store=/path/to/keystore/up-release-key.keystore
key.alias=\/my-release-key
#
# 3. App bauen, dabei unbedingt darauf achten, dass vorher alle Plugins hinzugefügt wurden (fullbuild)!
#
sh script\fullbuild.sh android build
#
# 4. Release bauen und ggf. Passwort eingeben
#
sh script\release-android.sh
#
# 5. In das Release-Verzeichnis wechseln
#
cd platforms\android\build\outputs\apk
#
# 6. Fertig! MobileUP-release.apk kann jetzt installiert / veröffentlicht werden
#
adb install android-release.apk

#
# Wer manuell signieren möchte, tut dies mit
#
jarsigner -verbose -keystore <keystore> android-release-unaligned.apk /my-release-key
zipalign -v 4 android-release-unaligned.apk android-release.apk

```

Falls es beim 3. oder 4. Schritt eine Fehlermeldung gibt, dass sdk.dir nicht gesetzt ist, hilft es, eine Systemvariable ANDROID_HOME anzulegen, die auf das Android-SDK zeigt. Bei mir sah das dann so aus:
```
ANDROID_HOME C:\Program Files (x86)\Android\android-sdk
```
Außerdem kann es passieren, dass im 6. Schritt zipalign nicht gefunden wird. Hier hilft es, die PATH-Variable zu erweitern. Dabei muss die installierte Android-SDK-Version beachtet werden (hier 20.0.0):
```
%ANDROID_HOME%\build-tools\20.0.0
```
Bei mir war danach außerdem ein Neustart nötig.

# Plugins

Eine aktuelle Übersicht der aktuell verwendeten Plugins lässt sich in der [config.xml](https://github.com/University-of-Potsdam-MM/UP.App/blob/master/config.xml) einsehen.