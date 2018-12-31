# Notification
Üzenet megjelenítő értesítés,amelyet az FCM SDK automatikusan kezel.
## Felhasználási cél
Az FCM automatikusan megjeleníti az üzenetet a felhasználó eszközén az alkalmazás nevében. Előre meghatározott felhasználó által látható gombokkal és egy opcionális adattömeg egyedi kulcsérték párokkal.
## Küldés módja
1. Megbízható környezetben mint a [Cloud Functions](https://firebase.google.com/docs/functions/) vagy a saját alkalmazás szerver, az [Admin SDK](https://firebase.google.com/docs/cloud-messaging/admin/) vagy az [FCM Server Protocols](https://firebase.google.com/docs/cloud-messaging/server#choose) használatos: Állítsa be az értesítési kulcsot. Lehet opcionális adathordozó. Mindig összecsukható.
2. Az FCM konzol értesítés szerkesztőjének használata: Enter the Message Text, Title, etc., and send. Add optional data payload by providing Custom data.
# Data
Az ügyfél alkalmazás által felhasználandó.
## Felhasználási cél
A kliens alkalmazás felelős az értesítés feldolgozásáért. A Data típusú értesítés csak egyedi kulcs/érték párokkal rendelkezik.