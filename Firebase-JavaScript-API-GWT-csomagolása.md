# JsInterop
A GWT 2.8 verziójától áll rendelkezésre a [JsInterop](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html) (JavaScript interoperability) feature, amely natív JavaScript kóddal történő együttműködést egyszerűsíti le. A Firebase integrációban a JavaScript kód importálásra van szükség, ezért a JsInterop-t ebből a szemszögből vizsgáljuk.
## @JsType
A [@JsType](http://www.gwtproject.org/javadoc/latest/jsinterop/annotations/JsType.html) annotáció szerződést hoz létre a JavaScript világ és a Java típus rendszer között, azaz segítségével natív JavaScript osztályokat képezhetünk le GWT-ben.
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = '?')
```
Az **isNative = true** paraméterrel jelezzük, hogy natív típusról/osztályról van szó.
A **namespace** paraméterrel jelezzük, hogy mely JavaScript névtérben található az osztály.
A **name** paraméterrel pedig az osztály neve határozható meg.

A @JsType annotációval leképezett GWT Java osztály metódus és tulajdonság megnevezések meg kell, hogy egyezzenek a natív JavaScript osztály metódus és tulajdonság nevekkel.
## @JsMethod
A [@JsMethod](http://www.gwtproject.org/javadoc/latest/jsinterop/annotations/JsMethod.html) annotációval a natív JS osztály metódusai képezhetők le.
```java
@JsMethod(namespace = JsPackage.GLOBAL, name = '?')
```
A **namespace** és a **name** paraméterek használatával elkerülhető a GWT Java osztályon belüli név ütközés, azaz a **name** paraméterben megadva a JS osztály metódus eredeti nevét, a GWT osztályban már eltérő metódus nevet használhatunk.
## @JsProperty
A [@JsProperty](http://www.gwtproject.org/javadoc/latest/jsinterop/annotations/JsProperty.html) annotációval a natív JavaScript osztály tulajdonságainak jelölésére szolgál.
```java
@JsProperty(namespace = JsPackage.GLOBAL, name = '?')
```
A **namespace** és a **name** paraméterek használatával elkerülhető a GWT Java osztályon belüli név ütközés, azaz a **name** paraméterben megadva a JavaScript osztály tulajdonság eredeti nevét, a GWT osztályban már eltérő tulajdonság nevet használhatunk. Mivel a natív JavaScript osztály tulajdonságai getterekkel és setterekkel érhetők el GWT Java-ban, a tulajdonság neve elé **get** vagy **set** előtagot kell tenni attól függően, hogy olvasni vagy írni szeretnénk a tulajdonságot. 
# firebase.app.App
A [firebase.app](https://firebase.google.com/docs/reference/js/firebase.app) névtér [App](https://firebase.google.com/docs/reference/js/firebase.app.App) osztálya a Firebase szolgáltatásokat inicializálja és teszi elérhetővé.
GWT-ben a JsInterop segítségével lehet leképezni a JavaScript osztályt GWT Java osztályra. Így a firebase.app.App JavaScript osztály GWT leképezése az io.crs.hsys.client.core.firebase.Firebase osztály.

```java
@JsType(isNative = true, namespace = "firebase.app", name = "App")
public class Firebase {

   /**
    * Mivel a firebase névtérben található initializeApp metódus a firebase.app 
    * névtérben található App osztályt adja vissza, ésszerű azt a firebase.app.App 
    * osztályt leképező osztályban leképezni.
    *
    * @param config non-null Object
    * @return Firebase azaz firebase.app.App 
    */
   @JsMethod(namespace = "firebase")
   public static native Firebase initializeApp(Config config);

   /**
    * A firebase.app.App osztály name tulajdonsága.
    * The (read-only) name for this app. The default app's name is "[DEFAULT]".
    * 
    * @return string
    */
   @JsProperty
   public native String getName();

   /**
    * A firebase.app.App osztály messaging metódusa.
    * 
    * Gets the Messaging service for the current app.
    * 
    * @return non-null firebase.messaging.Messaging
    */
   public native Messaging messaging();
}
```


# firebase.messaging.Messaging