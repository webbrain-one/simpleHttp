

simple-cordova-HTTP
==================

Plugin de Cordova / Phonegap para comunicarse con servidores HTTP. Soporta Android. Usa RxAndroid OkHttp Retrofit. Soporta iOS. Usa AFNetWorking 3.0.

## Uso

``` 
cordova plugin add https://github.com/AaaCabbage/simpleHttp.git
```

## Android

```
En las dependencias de tu build.gradle agrega
    compile 'com.squareup.okhttp3:okhttp:3.4.1'
    compile 'com.squareup.okio:okio:1.9.0'
    compile 'io.reactivex:rxjava:1.1.9'
    compile 'io.reactivex:rxandroid:1.2.1'
    compile 'com.squareup.retrofit2:retrofit:2.1.0'
    compile 'com.squareup.retrofit2:adapter-rxjava:2.1.0'
```
