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

## Entwicklung zur Releaseversion am Beispiel von Reflect.UP

siehe auch http://www.adamwadeharris.com/sign-publish-phonegap-app-google-play-store-windows/
```
#
# 1. Anlegen eines Keystore
#
keytool -genkey -v -keystore app_name.keystore -alias app_name -keyalg RSA -keysize
2048 -validity 10000
#
# 2 in platforms/android die Datei ant.properties anlegen mit folgendem Inhalt
#
key.store=/path/to/keystore/appname.keystore
key.alias=app_name
#
# 3. App bauen
#
phonegap build android
#
# 4. Release bauen
#
cd platforms/android
ant release
#
# 5. Signierung der App und ggf. Passwort eingeben
#
cd bin
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore /path/to/keystore/app_name.keystore AppName-release-unsigned.apk app_name
#
# 6. Überprüfung
#
jarsigner -verify -verbose -certs AppName-release-unsigned.apk
#
# 7. Falls Warnung angezeigt wird, dann
#
zipalign -v 4 AppName-release-unsigned.apk AppName.apk
```

# Plugins

- org.apache.cordova.inappbrowser
- org.apache.cordova.splashscreen
- org.apache.cordova.dialogs
- nl.x-services.plugins.calendar
- org.apache.cordova.device
- org.apache.cordova.network-information

http://plugins.cordova.io/#/package/org.apache.cordova.network-information