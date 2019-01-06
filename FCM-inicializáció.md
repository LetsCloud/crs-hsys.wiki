# Firebase hozzáadás
Az FCM használata céljából az alábbi Firebase modulokat kell hozzáadni a GWT alkalmazásunk host oldalához:
```HTML
<script src="https://www.gstatic.com/firebasejs/5.7.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/5.7.1/firebase-messaging.js"></script>
```
# Inicializáció
A Firebase inicializációra az AbstractAppBootstrapper osztály onBootstrap() metódusában kerítünk sort. Először beolvassuk az inicializációhoz szükséges adatokat, amelyeket a Firebase konzolról szereztünk be, meghívjuk a initializeApp metódust.
```Java
private void initFirebase() {
   globalConfigResource.withCallback(new AbstractAsyncCallback<List<GlobalConfigDto>>() {   
      @Override
      public void onSuccess(List<GlobalConfigDto> result) {
         Config config = new Config();
         config.setApiKey(getGlobalSetting(result, GlobalParam.FB1_API_KEY.name()));
         config.setAuthDomain(getGlobalSetting(result, GlobalParam.FB2_AUTH_DOMAIN.name()));
         config.setDatabaseURL(getGlobalSetting(result, GlobalParam.FB3_DATABASE_URL.name()));
         config.setProjectId(getGlobalSetting(result, GlobalParam.FB4_PROJECT_ID.name()));
         config.setStorageBucket(getGlobalSetting(result, GlobalParam.FB5_STORAGE_BUCKET.name()));
         config.setMessagingSenderId(getGlobalSetting(result, GlobalParam.FB6_MESSAGE_SENDER_ID.name()));

         Firebase firebase = Firebase.initializeApp(config);
         messagingManager.setFirebase(firebase);

         configPwaManagerLoop(manifest, 0);
      }
   }).getAll();
}
```
