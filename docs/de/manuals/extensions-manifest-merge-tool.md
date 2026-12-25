---
title: Native Erweiterungen - Werkzeuge zum Zusammenführen von Manifesten
brief: Dieses Handbuch beschreibt, wie das Zusammenführen von Anwendungsmanifesten funktioniert
---

# Anwendungsmanifeste {#application-manifests}

Auf einigen Plattformen unterstützt Defold Erweiterungen (extensions), die Ausschnitte (oder Stubs) von Anwendungsmanifesten bereitstellen.
Dabei kann es sich um einen Teil einer Datei namens `AndroidManifest.xml`, `Info.plist` oder `engine_template.html` handeln.

Die Manifest-Stubs der Erweiterungen werden nacheinander angewendet, ausgehend vom Basismanifest der Anwendung.
Das Basismanifest ist entweder das Standardmanifest (in `builtins\manifests\<platforms>\...`) oder ein benutzerdefiniertes Manifest, das du bereitstellst.

## Benennung und Struktur {#naming-and-structure}

Die Manifeste der Erweiterung müssen in einer bestimmten Verzeichnisstruktur abgelegt werden, damit die Erweiterung wie vorgesehen funktioniert.

    /myextension
        ext.manifest
        /manifests
            /android
                AndroidManifest.xml
            /ios
                Info.plist
            /osx
                Info.plist
            /web
                engine_template.html


## Android

Die Android-Plattform verfügt bereits über ein Werkzeug zum Zusammenführen von Manifesten (auf Basis von `ManifestMerger2`), das Defold innerhalb von `bob.jar` zum Zusammenführen von Manifesten verwendet.
Eine vollständige Anleitung zum Ändern deiner Android-Manifeste findest du in der [Android-Dokumentation](https://developer.android.com/studio/build/manifest-merge).

::: important
Wenn du `android:targetSdkVersion` für deine App nicht im Manifest deiner Erweiterung festlegst, werden die folgenden Berechtigungen automatisch hinzugefügt:  `WRITE_EXTERNAL_STORAGE`, `READ_PHONE_STATE`, `READ_EXTERNAL_STORAGE`. Weitere Informationen dazu findest du [hier](https://developer.android.com/studio/build/manifest-merge#implicit_system_permissions) in der offiziellen Dokumentation.
Das Defold-Team empfiehlt folgende Angabe: `<uses-sdk android:targetSdkVersion="{{android.target_sdk_version}}" />`
:::
### Beispiel {#example}

Basismanifest

```xml
    <?xml version='1.0' encoding='utf-8'?>
    <manifest xmlns:android='http://schemas.android.com/apk/res/android'
            package='com.defold.testmerge'
            android:versionCode='14'
            android:versionName='1.0'
            android:installLocation='auto'>
        <uses-feature android:required='true' android:glEsVersion='0x00020000' />
        <uses-sdk android:minSdkVersion='21' android:targetSdkVersion='26' />
        <application android:label='Test Project' android:hasCode='true'>
        </application>
        <uses-permission android:name='android.permission.VIBRATE' />
    </manifest>
```

Manifest der Erweiterung:

```xml
    <?xml version='1.0' encoding='utf-8'?>
    <manifest xmlns:android='http://schemas.android.com/apk/res/android' package='com.defold.testmerge'>
         <uses-sdk android:targetSdkVersion="{{android.target_sdk_version}}" />
        <uses-feature android:required='true' android:glEsVersion='0x00030000' />
        <application>
            <meta-data android:name='com.facebook.sdk.ApplicationName'
                android:value='Test Project' />
            <activity android:name='com.facebook.FacebookActivity'
              android:theme='@android:style/Theme.Translucent.NoTitleBar'
              android:configChanges='keyboard|keyboardHidden|screenLayout|screenSize|orientation'
              android:label='Test Project' />
        </application>
    </manifest>
```

Ergebnis

```xml
    <?xml version='1.0' encoding='utf-8'?>
    <manifest xmlns:android='http://schemas.android.com/apk/res/android'
        package='com.defold.testmerge'
        android:installLocation='auto'
        android:versionCode='14'
        android:versionName='1.0' >
        <uses-sdk
            android:minSdkVersion='21'
            android:targetSdkVersion='26' />
        <uses-permission android:name='android.permission.VIBRATE' />
        <uses-feature
            android:glEsVersion='0x00030000'
            android:required='true' />
        <application
            android:hasCode='true'
            android:label='Test Project' >
            <meta-data
                android:name='com.facebook.sdk.ApplicationName'
                android:value='Test Project' />
            <activity
                android:name='com.facebook.FacebookActivity'
                android:configChanges='keyboard|keyboardHidden|screenLayout|screenSize|orientation'
                android:label='Test Project'
                android:theme='@android:style/Theme.Translucent.NoTitleBar' />
        </application>
    </manifest>
```

## iOS / macOS

Für die Datei `Info.plist` verwendet Defold eine eigene Implementierung zum Zusammenführen von Listen und Wörterbüchern (Dictionaries). Du kannst an Schlüsseln die Attribute zur Steuerung der Zusammenführung `merge`, `keep` oder `replace` angeben; dabei ist `merge` der Standard.

### Beispiel {#example-1}

Basismanifest

```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <!DOCTYPE plist PUBLIC '-//Apple//DTD PLIST 1.0//EN' 'http://www.apple.com/DTDs/PropertyList-1.0.dtd'>
    <plist version='1.0'>
    <dict>
        <key>NSAppTransportSecurity</key>
        <dict>
            <key>NSExceptionDomains</key>
            <dict>
                <key>foobar.net</key>
                <dict>
                    <key>testproperty</key>
                    <true/>
                </dict>
            </dict>
        </dict>
        <key>INT</key>
        <integer>8</integer>

        <key>REAL</key>
        <real>8.0</real>

        <key merge='keep'>BASE64</key>
        <data>SEVMTE8gV09STEQ=</data>

        <key>Array1</key>
        <array>
            <dict>
                <key>Foobar</key>
                <array>
                    <string>a</string>
                </array>
            </dict>
        </array>

        <key merge='keep'>Array2</key>
        <array>
            <dict>
                <key>Foobar</key>
                <array>
                    <string>a</string>
                </array>
            </dict>
        </array>
    </dict>
    </plist>
```

Manifest der Erweiterung:

```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <!DOCTYPE plist PUBLIC '-//Apple//DTD PLIST 1.0//EN' 'http://www.apple.com/DTDs/PropertyList-1.0.dtd'>
    <plist version='1.0'>
    <dict>
        <key>NSAppTransportSecurity</key>
        <dict>
            <key>NSExceptionDomains</key>
            <dict>
                <key>facebook.com</key>
                <dict>
                    <key>NSIncludesSubdomains</key>
                    <true/>
                    <key>NSThirdPartyExceptionRequiresForwardSecrecy</key>
                    <false/>
                </dict>
            </dict>
        </dict>
        <key>INT</key>
        <integer>42</integer>

        <key merge='replace'>REAL</key>
        <real>16.0</real>

        <key>BASE64</key>
        <data>Rk9PQkFS</data>

        <key>Array1</key>
        <array>
            <dict>
                <key>Foobar</key>
                <array>
                    <string>b</string>
                </array>
            </dict>
        </array>

        <key>Array2</key>
        <array>
            <dict>
                <key>Foobar</key>
                <array>
                    <string>b</string>
                </array>
            </dict>
        </array>
    </dict>
    </plist>
```

Ergebnis:

```xml
    <?xml version='1.0'?>
    <!DOCTYPE plist SYSTEM 'file://localhost/System/Library/DTDs/PropertyList.dtd'>
    <plist version='1.0'>
        <dict>
            <key>NSAppTransportSecurity</key>
            <dict>
                <key>NSExceptionDomains</key>
                <dict>
                    <key>foobar.net</key>
                    <dict>
                        <key>testproperty</key>
                        <true/>
                    </dict>
                    <key>facebook.com</key>
                    <dict>
                        <key>NSIncludesSubdomains</key>
                        <true/>
                        <key>NSThirdPartyExceptionRequiresForwardSecrecy</key>
                        <false/>
                    </dict>
                </dict>
            </dict>

            <key>INT</key>
            <integer>8</integer>

            <key>REAL</key>
            <real>16.0</real>

            <key>BASE64</key>
            <data>SEVMTE8gV09STEQ=</data>

            <key>INT</key>
            <integer>42</integer>

            <key>Array1</key>
            <array>
                <dict>
                    <key>Foobar</key>
                    <array>
                        <string>a</string>
                        <string>b</string>
                    </array>
                </dict>
            </array>

            <key>Array2</key>
            <array>
                <dict>
                    <key>Foobar</key>
                    <array>
                        <string>a</string>
                    </array>
                </dict>
                <dict>
                    <key>Foobar</key>
                    <array>
                        <string>b</string>
                    </array>
                </dict>
            </array>
        </dict>
    </plist>
```

Das Ergebnis enthält beide Ausnahmedomains und beide `INT`-Einträge. Die Erweiterung überschreibt `REAL` mit `replace`. Im Basismanifest sorgt `keep` dafür, dass `BASE64` erhalten bleibt und an `Array2` ein separates Dictionary angehängt wird. In `Array1` werden die Dictionaries standardmäßig zusammengeführt.

## HTML5

In der HTML-Vorlage hat jeder Abschnitt einen Namen, damit die Abschnitte einander zugeordnet werden können (z. B. „engine-start“).
Du kannst dann die Attribute `merge` oder `keep` angeben. `merge` ist der Standard.

### Beispiel {#example-2}

Basismanifest

```html
    <!DOCTYPE html>
    <html>
    <body>
     <script id='engine-loader' type='text/javascript' src='dmloader.js'></script>
     <script id='engine-setup' type='text/javascript'>
     function load_engine() {
         var engineJS = document.createElement('script');
         engineJS.type = 'text/javascript';
         engineJS.src = '{{exe-name}}_wasm.js';
         document.head.appendChild(engineJS);
     }
     </script>
     <script id='engine-start' type='text/javascript'>
         load_engine();
     </script>
    </body>
    </html>
```

Manifest der Erweiterung

```html
    <html>
    <body>
     <script id='engine-loader' type='text/javascript' src='mydmloader.js'></script>
     <script id='engine-start' type='text/javascript' merge='keep'>
         my_load_engine();
     </script>
    </body>
    </html>
```

Ergebnis

```html
    <!doctype html>
    <html>
    <head></head>
    <body>
        <script id='engine-loader' type='text/javascript' src='mydmloader.js'></script>
        <script id='engine-setup' type='text/javascript'>
            function load_engine() {
                var engineJSdocument.createElement('script');
                engineJS.type = 'text/javascript';
                engineJS.src = '{{exe-name}}_wasm.js';
                document.head.appendChild(engineJS);
            }
        </script>
        <script id='engine-start' type='text/javascript' merge='keep'>
            my_load_engine(
        </script>
    </body>
    </html>
```
