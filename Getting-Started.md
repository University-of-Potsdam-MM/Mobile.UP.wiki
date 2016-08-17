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
sh script/fullbuild.sh ios
```
Es wird eine Apple Developer ID benötigt um die Applikation auf einem Testgerät laufen zu lassen.

In Xcode kann das erstellte Projekt (unter _platforms > ios > Mobile.UP.xcodeproj_) jedoch einfach im Simulator ausgeführt werden.


### android

Möglicherweise muss zuvor [ant](http://ant.apache.org/manual/install.html) und [android sdk](https://developer.android.com/sdk/installing/index.html) (target 19) installiert werden (unter OSX am einfachsten mit homebrew `brew install ant` und `brew install android-sdk`)

```
sh script/fullbuild.sh android
```

Soll die Applikation auf einem Gerät ausgeführt werden muss dieses vor dem fullbuild angeschlossen werden.
Ansonsten kann auch ein Android Virtual Device [avd](http://developer.android.com/tools/devices/managing-avds.html) erstellt werden.

### Bei tiefgreifenden Änderungen

zB Plugins hinzufügen
```
phonegap run android
sh script\fullbuild android
```

Um javascript Console auf Gerät ansehen zu können:
```
adb logcat CordovaLog:D *:S
# Cordova 4
adb logcat chromium:D SystemWebViewClient:D *:S
```



## Entwicklung zur Releaseversion

Die Anleitung ist auf PhoneGap 3.6.0-0.21.19 ausgelegt. Siehe auch http://www.adamwadeharris.com/sign-publish-phonegap-app-google-play-store-windows/
```
#
# 1. Keystore aus dem SVN laden
#
[...]/GoesslerApp/up-release-key.keystore
Passwort bei Alex oder Hendrik erfragen
#
# 2. In platforms/android die Datei ant.properties anlegen mit folgendem Inhalt
#
key.store=/path/to/keystore/up-release-key.keystore
key.alias=\/my-release-key
#
# 3. App bauen, dabei unbedingt darauf achten, dass vorher alle Plugins hinzugefügt wurden (fullbuild)!
#
phonegap build android
#
# 4. Release bauen und ggf. Passwort eingeben
#
cd platforms/android
ant release
#
# 5. In das Release-Verzeichnis wechseln
#
cd bin
#
# 6. Fertig! MobileUP-release.apk kann jetzt installiert / veröffentlicht werden
#
adb install MobileUP-release.apk

#
# 7. Optional (Sign In Release Mode)
#
jarsigner -verbose -keystore <keystore> MobileUP-release-unsigned.apk <alias>

#
# 8 Zipalign
#
zipalign -v 4 MobileUP-release-unsigned.apk MobileUP.apk

```

Falls es beim 4. Schritt eine Fehlermeldung gibt, dass sdk.dir nicht gesetzt ist, hilft es, eine Systemvariable ANDROID_HOME anzulegen, die auf das Android-SDK zeigt. Bei mir sah das dann so aus:
```
ANDROID_HOME C:\Program Files (x86)\Android\android-sdk
```
Außerdem kann es passieren, dass im 6. Schritt zipalign nicht gefunden wird. Hier hilft es, die PATH-Variable zu erweitern. Dabei muss die installierte Android-SDK-Version beachtet werden (hier 20.0.0):
```
%ANDROID_HOME%\build-tools\20.0.0
```
Bei mir war danach außerdem ein Neustart nötig.

# Plugins

Eine aktuelle Übersicht der aktuell verwendeten Plugins lässt sich unter [script/add-plugins.sh](https://github.com/University-of-Potsdam-MM/UP.App/blob/master/script/add-plugins.sh) einsehen.