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
# Firebase API 
## firebase.app.App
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
    * A firebase.app.App osztály messaging metódusát adja vissza.
    * Gets the Messaging service for the current app.
    * 
    * @return non-null firebase.messaging.Messaging
    */
   public native Messaging messaging();
}
```
## firebase.messaging.Messaging
A Messaging osztály tulajdonságai és metódusai a Firebase Cloud Messaging (FCM) funkcióit szolgálja.
```java
@JsType(isNative = true, namespace = "firebase.messaging", name = "Messaging")
public class Messaging {

   /**
    * deleteToken
    * 
    * To forceably stop a registration token from being used, delete it by calling
    * this method. Calling this method will stop the periodic data transmission to
    * the FCM backend.
    * 
    * @param token string The token to delete. Value must not be null.
    * @return firebase.Promise The promise resolves when the token has been
    *         successfully deleted.
    */
   public native Promise<Void, Error> deleteToken(String token);
 
   /**
    * getToken
    * 
    * After calling requestPermission() you can call this method to get an FCM
    * registration token that can be used to send push messages to this user. The
    * generated registration token is used to identify the web app instance and
    * periodically sends data to the Firebase backend. To stop this, call
    * firebase.messaging.Messaging#deleteToken.
    * 
    * @return firebase.Promise containing string The promise resolves if an FCM
    *         token can be retrieved. This method returns null if the current
    *         origin does not have permission to show notifications.
    */
   public native Promise<String, Error> getToken();

   /**
    * onMessage
    * 
    * When a push message is received and the user is currently on a page for your
    * origin, the message is passed to the page and an onMessage() event is
    * dispatched with the payload of the push message.
    * 
    * NOTE: These events are dispatched when you have called
    * setBackgroundMessageHandler() in your service worker.
    * 
    * @param nextOrObserver (non-null function(non-null Object) or non-null Object)
    *                       This function, or observer object with next defined, is
    *                       called when a message is received and the user is
    *                       currently viewing your page.
    * @return function() To stop listening for messages execute this returned
    *         function.
    */
   public native Fnx.NoArg onMessage(Fnx.Arg nextOrObserver);

   /**
    * onTokenRefresh
    * 
    * You should listen for token refreshes so your web app knows when FCM has
    * invalidated your existing token and you need to call getToken() to get a new
    * token.
    * 
    * @param nextOrObserver (non-null function(non-null Object) or non-null Object)
    *                       This function, or observer object with next defined, is
    *                       called when a token refresh has occurred.
    * @return function() To stop listening for token refresh events execute this
    *         returned function.
    */
   public native Fnx.NoArg onTokenRefresh(Fnx.NoArg nextOrObserver);

   /**
    * requestPermission
    * 
    * Notification permissions are required to send a user push messages. Calling
    * this method displays the permission dialog to the user and resolves if the
    * permission is granted.
    * 
    * @return firebase.Promise The promise resolves if permission is granted.
    *         Otherwise, the promise is rejected with an error.
    */
   public native Promise<Void, Error> requestPermission();

   /**
    * setBackgroundMessageHandler
    * 
    * FCM directs push messages to your web page's onMessage() callback if the user
    * currently has it open. Otherwise, it calls your callback passed into
    * setBackgroundMessageHandler().
    * 
    * Your callback should return a promise that, once resolved, has shown a
    * notification.
    * 
    * @param callback
    */
   public native void setBackgroundMessageHandler(Fnx.NoArg callback);

   /**
    * usePublicVapidKey
    * 
    * To set your own server application key, you can specify here the public key
    * you set up from the Firebase Console under the Settings options.
    * 
    * @param publicKey A URL safe base64 encoded server application key. Value must
    *                  not be null.
    */
    public native void usePublicVapidKey(String publicKey);

   /**
    * useServiceWorker
    * 
    * To use your own service worker for receiving push messages, you can pass in
    * your service worker registration in this method.
    * 
    * @param registration The service worker registration you wish to use for push
    *                     messaging.
    * 
    *                     Value must not be null.
    */
   public native void useServiceWorker(ServiceWorkerRegistration registration);
}
```
# MessagingManager
A MessagingManager az előzőekben leképezett Firebase API osztályokat felhasználva képez egy kommunikációs felületet, amelyen keresztül az értesítésekkel kapcsolatos összes funkció könnyedén elérhető.
## useServiceWorker
A useServiceWorker metódussal a ServiceWorker regsiztráció adható át az FCM-nek. Az FCM a ServiceWorker segítségével továbbítja az értesítéseket az appunknak.
## requestPermission

## getToken

## onTokenRefresh

## onMessage

