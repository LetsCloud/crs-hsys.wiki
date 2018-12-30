A kliens oldal többnyire [SPA](https://en.wikipedia.org/wiki/Single-page_application) és [REST](https://hu.wikipedia.org/wiki/REST) alapú adatkommunikációt használ, ezért felmerült a kérdés, hogy szükséges e [CSRF](https://hu.wikipedia.org/wiki/Cross-site_request_forgery) védelem beállítása a [Spring Securtiy](https://spring.io/projects/spring-security)-ben.

Mivel az előfizetők regisztrációja hagyományos WEB alkalmazás ([MPA](https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58)) úgy döntöttem, hogy legyen CSRF védelem.

A döntés a Spring Security és kliens oldali [GWTP Rest Dispatch](https://dev.arcbees.com/gwtp/communication/) kommunikációs könyvtár mélyebb megismerését vonta magával. Ugyanis a Spring Security egyszerű XML config beállítását követőn

```XML
<http>
   <!-- ... -->
   <csrf />
</http>
```
REST kommunikációs problémák jelentkeztek.

## POST típusú HTTP kérés esetén 403-s hiba
A [403-s hiba](https://en.wikipedia.org/wiki/HTTP_403) azt jelenti, hogy a szerver olvasta a kérést, de valamilyen hiányosság miatt nem teljesíti azt. Jelen esetben a szerver és a kliens oldal közötti CSRF token meg nem értése okozta a hiányosságot.
### Hagyományos WEB oldal CSRF védelme
A CSRF védelem a munkamenet létrehozásakor a szerver által generált és a kliensek részére megküldött CSRF token a POST, PUT, PATCH és DELETE típusú HTTP kérések fejlécében történő visszaküldésével valósul meg. Ezért először a [hagyományos WEB oldalakba építettem be a CSRF token visszaküldését biztosító input HTML elemet](https://www.baeldung.com/csrf-thymeleaf-with-spring-security).
```HTML
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}" />
```
> Nem csak a védett, hanem a nyilvános oldalakat (pld. login) is kell CSRF védeni, kivéve a logout. 
### Logout oldal CSRF védelmének mellőzése
Azonban a logout oldal virtuálisan létezik, nincs HTML nézete, ezért a CSRF token küldése sem építhető be. Így azt mellőzni kell a CSRF token ellenőrzés alkalmával, egyébként logout alkalmával jön a 403-s hiba. Ennek módja a csrfSecurityRequestMatcher alkalmazása
```XML
<http>
   <!-- ... -->
   <csrf token-repository-ref="tokenRepository"
      request-matcher-ref="csrfSecurityRequestMatcher" />
</http>

<beans:bean id="csrfSecurityRequestMatcher"
   class="io.crs.hsys.server.security.CsrfSecurityRequestMatcher" />
```
```java
public class CsrfSecurityRequestMatcher implements RequestMatcher {
    private Pattern allowedMethods = Pattern.compile("^(GET|POST|HEAD|TRACE|OPTIONS)$");
    private RegexRequestMatcher unprotectedMatcher = new RegexRequestMatcher("/logout", null);

    @Override
    public boolean matches(HttpServletRequest request) {
        if(allowedMethods.matcher(request.getMethod()).matches()){
            return false;
        }
        return !unprotectedMatcher.matches(request);
    }
}
```
### SPA alkalmazás REST adatkommunikációjának CSRF védelme
Természetesen a kliens oldali GWTP Rest Dispatch kommunikációs könyvtár rendelkezik beépített CSRF védelemmel, de mivel a CSRF-nek is van tbbö megnevezése (pld. XSRF), a HTTP kérés fejlécében tárolt CSRF token paraméter nevének sem egységes a neve. A Spring Security által használt alapértelmezett paraméter név **X-CSRF-TOKEN**, ezzel szemben a GWTP Rest Dispatch **X-CSRF-Token** nevet használ. A játék kedvéért mindkét oldalon megváltoztattam a paraméter neveket.

**Sring Security**
```XML
<http>
   <!-- ... -->
   <csrf token-repository-ref="tokenRepository"
      request-matcher-ref="csrfSecurityRequestMatcher" />
</http>

<beans:bean id="tokenRepository"
   class="org.springframework.security.web.csrf.CookieCsrfTokenRepository">
   <beans:property name="cookieHttpOnly" value="false" />
   <beans:property name="headerName" value="**XSRF-TOKEN**" />
</beans:bean>

<beans:bean id="csrfSecurityRequestMatcher"
   class="io.crs.hsys.server.security.CsrfSecurityRequestMatcher" />
```
**GWTP Rest Dispatch**
```java
public class ServiceModule extends AbstractPresenterModule {
   private static final Logger logger = Logger.getLogger(ServiceModule.class.getName());

   @Override
   protected void configure() {
      RestDispatchAsyncModule.Builder rdapBuilder = new RestDispatchAsyncModule.Builder();
      install(rdapBuilder.xsrfTokenHeaderName("**XSRF-TOKEN**").core()
         .responseDeserializer(CustomResponseDeserializer.class).build());
      bindConstant().annotatedWith(SecurityCookie.class).to("JSESSIONID");
   }
   ...
}
```

 
 

