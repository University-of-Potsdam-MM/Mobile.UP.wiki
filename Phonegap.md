```
npm -g update phonegap
```

```
adb logcat CordovaLog:D *:S
```

```
phonegap run android
sh script\fullbuild android
```

## Entwicklung zur Releaseversion

siehe auch http://www.adamwadeharris.com/sign-publish-phonegap-app-google-play-store-windows/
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
# 5. Überprüfung
#
jarsigner -verify -certs MobileUP-release.apk
#
# 6. Falls Warnung angezeigt wird, dann
#
zipalign -v 4 MobileUP-release.apk MobileUP.apk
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

- org.apache.cordova.inappbrowser
- org.apache.cordova.splashscreen
- org.apache.cordova.dialogs
- nl.x-services.plugins.calendar
- org.apache.cordova.device
- org.apache.cordova.network-information

http://plugins.cordova.io/#/package/org.apache.cordova.network-information