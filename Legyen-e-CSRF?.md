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

### A POST típusú kérések 403-s HTTP hibára futottak szerver oldalon
A [403-s HTTP hiba](https://en.wikipedia.org/wiki/HTTP_403) azt jelenti, hogy a szerver olvasta a kérést, de valamilyen hiányosság miatt nem teljesíti azt. Jelen esetben a szerver és a kliens oldal közötti CSRF token meg nem értése okozta a hiányosságot.

A CSRF védelem a munkamenet létrehozásakor a szerver által generált és a kliensek részére megküldött CSRF token a POST, PUT, PATCH és DELETE típusú HTTP kérések fejlécében történő visszaküldésével valósul meg. Ezért először a hagyományos WEB oldalakba építettem a CSRF token visszaküldését biztosító input HTML elemet.
```HTML
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}" />
```

  
 

