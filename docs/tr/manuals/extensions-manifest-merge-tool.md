---
title: Yerel kod eklentileri - Bildirim birleştirme araçları
brief: Bu kılavuz, uygulama bildirimlerinin birleştirilmesinin nasıl çalıştığını açıklar
---

# Uygulama bildirimleri

Bazı platformlarda, eklentilerin (extension) uygulama bildirimi (application manifest) parçaları (snippet veya stub) sağlamasını destekliyoruz.
Bu, bir `AndroidManifest.xml`, `Info.plist` veya `engine_template.html` dosyasının bir bölümü olabilir

Her eklentinin bildirim parçası, uygulamanın temel bildiriminden başlanarak sırayla uygulanır.
Temel bildirim, varsayılan bildirim (`builtins\manifests\<platforms>\...` konumundaki) veya kullanıcının sağladığı özel bir bildirimdir.

## Adlandırma ve yapı

Eklentinin amaçlandığı gibi çalışabilmesi için eklenti bildirimlerinin belirli bir yapıya göre yerleştirilmesi gerekir.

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

Android platformunda zaten bir bildirim birleştirme aracı (`ManifestMerger2` tabanlı) vardır ve bildirimleri birleştirmek için bu aracı `bob.jar` içinde kullanıyoruz.
Android bildirimlerinizi nasıl değiştireceğinize ilişkin tüm yönergeler için [Android belgelerine](https://developer.android.com/studio/build/manifest-merge) bakın

::: important
Eklenti bildiriminizde uygulamanızın `android:targetSdkVersion` değerini ayarlamazsanız şu izinler otomatik olarak eklenir:  `WRITE_EXTERNAL_STORAGE`, `READ_PHONE_STATE`, `READ_EXTERNAL_STORAGE`. Bu konuda daha fazla bilgiyi [buradaki](https://developer.android.com/studio/build/manifest-merge#implicit_system_permissions) resmî belgelerde bulabilirsiniz.
Şunu kullanmanızı öneririz: `<uses-sdk android:targetSdkVersion="{{android.target_sdk_version}}" />`
:::
### Örnek

Temel bildirim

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

Eklenti bildirimi:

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

Sonuç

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

`Info.plist` dosyasında listeleri ve sözlükleri birleştirmek için kendi uygulamamızı kullanıyoruz. Anahtarlarda birleştirme işaretçisi öznitelikleri olarak `merge`, `keep` veya `replace` belirtilebilir; varsayılan değer `merge` olur.

### Örnek

Temel bildirim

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

Eklenti bildirimi:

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

Sonuç:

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

Sonuçta her iki istisna alan adı ve her iki `INT` girdisi de yer alır. Uzantı `REAL` değerini değiştirmek için `replace` kullanır. Temel manifestte `keep`, `BASE64` değerini korur ve `Array2` dizisinin sonuna ayrı bir sözlük eklenmesini sağlar. `Array1` dizisinde sözlükler varsayılan olarak birleştirilir.

## HTML5

HTML şablonunda, bölümleri eşleştirebilmek için her birine bir ad verdik (örneğin "engine-start").
Ardından `merge` veya `keep` özniteliklerini belirtebilirsiniz. Varsayılan değer `merge` olur.

### Örnek

Temel bildirim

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

Eklenti bildirimi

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

Sonuç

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
