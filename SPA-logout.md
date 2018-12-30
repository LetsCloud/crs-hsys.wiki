A rendszer [Spring Framework](https://spring.io/projects/spring-framework)-n alapuló szerver oldali részének védelme a [Spring Security](https://spring.io/projects/spring-security)-vel biztosított. A SPA-k HTML és JavaScript kódja is védett erőforrások, ezért azok eléréséhez és elindításához mindenképp be kell jelentkezni.

Ha a felhasználó nincs belejelentkezve, a Spring Security testre szabott bejelentkező oldalán jelentkezhet be, majd betöltésre kerül a SPA.

A SPA használatát követő kijelentkezéskor a Spring Security logout oldalát kell meghívni, amely kilépteti a felhasználót, azonban a **logout-success-url** paraméterben beállított átirányítás a login oldalra nem működik.
```XML
<http>
   <...>
   <logout logout-url="/logout" logout-success-url="/login.html?logout" />
</http>
```
Ezért sikeres kijelentkezést követően külön meg kell hívni a **logout-success-url**-t.
```java
public static final String LOGOUT_URL = "logout";
public static final String LOGOUT_SUCCESS_URL = "login.html?logout";

@Override
public void logout() {
   RequestBuilder builder = new RequestBuilder(RequestBuilder.POST, GWT.getHostPageBaseURL() + LOGOUT_URL);

   try {
      Request response = builder.sendRequest("", new RequestCallback() {
         public void onResponseReceived(Request request, Response response) {
            Window.Location.replace(GWT.getHostPageBaseURL() + LOGOUT_SUCCESS_URL);
         }
         public void onError(Request request, Throwable exception) {
         }
      });
   } 
   catch (RequestException e) {
   }
}
```
