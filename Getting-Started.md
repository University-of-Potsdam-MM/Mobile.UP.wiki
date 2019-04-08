## Erste Schritte

Zunächst muss sichergestellt werden, dass Apache sowie der Node Package Manager [NPM](https://www.npmjs.com/package/npm) und [Ionic](https://ionicframework.com/) installiert sind.

### Android

Möglicherweise müssen zuvor [ant](http://ant.apache.org/manual/install.html) und [android sdk](https://developer.android.com/sdk/installing/index.html) (target 23) installiert werden (unter OSX am einfachsten mit homebrew `brew install ant` und `brew install android-sdk`)


## Hilfreiche Befehle

### Ressourcen (Icons, Splashscreens) für iOS erstellen

```
# Einzelne Resourcen nur für iOS neuerstellen
ionic cordova resources ios --force --icon
ionic cordova resources ios --force --splash
```

### NPM-Befehle

``` 
# List all installed Cordova Plugins
cordova plugin list

# Cordova Plugin entfernen (z.B. cordova-plugin-ionic-keyboard)
cordova plugin remove cordova-plugin-ionic-keyboard
``` 

#### Probleme mit Node-SASS:
- siehe https://github.com/sass/node-sass/issues/1098
```
sudo npm install -g --unsafe-perm node-sass
```




## Entwicklung zur Releaseversion

```
#
# 1. Keystore aus dem SVN laden
#
[...]/GoesslerApp/up-release-key.keystore
Passwort bei Alex erfragen

#
# 2. Abhängigkeiten und Repo aktualisieren
#
git pull
git submodule update 
npm install

#
# 3. App bauen (Android)
#
ionic cordova platform add android
ionic cordova prepare android
ionic cordova build android --prod --release

#
# 4. In das Release-Verzeichnis wechseln
#
cd platforms\android\app\build\outputs\apk\release

#
# 5. Signieren der App
#
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore up-release-key.keystore app-release-unsigned.apk /my-release-key

#
# 6. Applikation packen und fertig
#
zipalign -v 4 app-release-unsigned.apk MobileUP.apk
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

### iOS
Für den Build auf iOS ggf. das Legacy Build System wechseln.
Siehe https://stackoverflow.com/questions/52426643/missing-provisioning-profile-apps-must-contain-a-provisioning-profile-in-a-file

# Plugins

Eine aktuelle Übersicht der aktuell verwendeten Plugins lässt sich in der [config.xml](https://github.com/University-of-Potsdam-MM/UP.App/blob/master/config.xml) einsehen.