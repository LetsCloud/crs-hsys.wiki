A kliens oldal többnyire [SPA](https://en.wikipedia.org/wiki/Single-page_application) és [REST](https://hu.wikipedia.org/wiki/REST) alapú adatkommunikációt használ, ezért felmerült a kérdés, hogy szükséges e [CSRF](https://hu.wikipedia.org/wiki/Cross-site_request_forgery) védelem beállítása a [Spring Securtiy](https://spring.io/projects/spring-security)-ben.

Mivel az előfizetők regisztrációja hagyományos WEB alkalmazás ([MPA](https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58)) úgy döntöttem, hogy legyen CSRF védelem.

A Spring Security CSRF beállítást követően kiderült

