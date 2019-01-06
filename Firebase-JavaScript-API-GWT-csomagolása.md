# JsInterop
A GWT 2.8 verziójától áll rendelkezésre a [JsInterop](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html) (JavaScript interoperability) feature, amely natív JavaScript kóddal történő együttműködést egyszerűsíti le. A Firebase integrációban a JavaScript kód importálásra van szükség, ezért a JsInterop-t ebből a szemszögből vizsgáljuk.
## @JsType
A @JsType annotációval natív JavaScript osztályt képezhetünk le.
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = )
```
Az isNative = true paraméterrel jelezzük, hogy natív típusról/osztályról van szó.
A namaspace paraméterrel jelezzük, hogy mely JavaScript névtérben található az osztály.
A name paraéterrel pedig az osztály neve határozható meg.
# firebase.app.App
A [firebase.app](https://firebase.google.com/docs/reference/js/firebase.app) névtér [App](https://firebase.google.com/docs/reference/js/firebase.app.App) osztálya a Firebase szolgáltatásokat inicializálja és teszi elérhetővé.
GWT-ben a JsInterop segítségével lehet leképezni a JavaScript osztályt GWT Java osztályra. Így a firebase.app.App JavaScript osztály GWT leképezése az io.crs.hsys.client.core.firebase.Firebase osztály.

```java
@JsType(isNative = true, namespace = "firebase.app", name = "App")
public class Firebase {

   @JsMethod(namespace = "firebase")
   public static native Firebase initializeApp(Config config);

   @JsProperty
   public native String getName();

   public native Messaging messaging();
}
```


# firebase.messaging.Messaging