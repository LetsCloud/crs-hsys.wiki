A [Firebase Cloud Messagging](https://firebase.google.com/docs/cloud-messaging/) értesítésküldő rendszer beintegrálásakor szükségessé vált a [PWA](https://developers.google.com/web/progressive-web-apps/) technológia alapját képező [service workers](https://developers.google.com/web/fundamentals/primers/service-workers/) használata.

A service workers egy különálló JavaScript kód, amely a SPA meghívását követően hívódik meg, hogy a SPA működésétől függetlenül kisegítő feladatokat lásson el, mint pld. értesítések fogadása és továbbítása a böngésző felé.

Némi böngészés után leesett, hogy a Spring Security sikeres bejelentkezést mindig az utoljára lekérdezett erőforrást tölti be, ami a mi esetünkben a _service-worker.js_.

Megoldás, a service-worker.js-t ki kell vonni a bejelentkezéskor átirányítandó erőforrások köréből.
```XML
<http pattern="/service-worker.js" security="none" />
```

 