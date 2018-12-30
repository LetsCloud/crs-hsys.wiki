# A projekt célja
A projekt felhő alapú mobil Web alkalmazás(ok) fejlesztését szándékozik bemutatni [Google Application Engine](https://cloud.google.com/appengine/) (GAE) Java alapú szerver oldali, valamint [Google Web Toolkit](http://www.gwtproject.org/) (GWT) Java/JavaScript alapú kliens oldali technológiával.
## Google Application Engine
A Google Application Engine a [Google Cloud Platform](https://cloud.google.com/)(GCP) felhős infrastruktúra platform szolgáltatása ([PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service)) WEB alkalmazások fejlesztéséhez és működtetéséhez. A szolgáltatás több programozási nyelven (Node.js, Java, Ruby, C#, Go, Python és PHP), több féle futtató környezetet (Java esetén [standard 7](https://cloud.google.com/appengine/docs/standard/java/runtime), [standard 8](https://cloud.google.com/appengine/docs/standard/java/runtime-java8) és [flexibilis 8](https://cloud.google.com/appengine/docs/flexible/java/dev-jetty9)) tesz elérhetővé. A projekt indulása idején a Java 7-es környezet volt elérhető, így a szerver oldali kód még Java 7-ben leledzik. Az elkövetkező időszak nagy feladata a standard 8-as környezetre történő átállás.

A tranzakciós adatok tárolásáról a [GCP](https://cloud.google.com/) kínálatában található NOSQL [Cloud Datastore](https://cloud.google.com/datastore/) adatbáziskezelő gondoskodik, az adatok elemzésről pedig a [BigQuery](https://cloud.google.com/bigquery/) szolgáltatás.

A tranzakciós adatok objektum-relációs ([ORM](https://hu.wikipedia.org/wiki/Objektum-rel%C3%A1ci%C3%B3s_lek%C3%A9pz%C3%A9s)) leképzését az [Objectify](https://github.com/objectify/objectify) keretrendszer végzi.

A szerver oldali kód alap építő eleme a [Spring](https://spring.io/) keretrendszer, amely alap modulja ([Spring Framework](https://projects.spring.io/spring-framework/)) elsősorban a függőségek kezeléséről, valamint a REST kérések kiszolgálásáról gondoskodik. A keretrendszer [Spring Security](https://projects.spring.io/spring-framework/) modulja pedig az autentikációt szolgálja.
   
## Google Web Toolkit
A kliens oldali technológia alapját a Java 8 forrásból JavaScipt kódot fordító GWT határozza meg. A kliens oldali ökoszisztémát a nézetek vezérlését ([MVC](https://hu.wikipedia.org/wiki/Modell-n%C3%A9zet-vez%C3%A9rl%C5%91)) és a REST alapú adatkommunikációt megvalósító [GWTP](https://github.com/ArcBees/GWTP) keretrendszer, valamint a nézetek [Material Design](https://material.io/) jellegű kialakítását biztosító [GwtMaterialDesign](https://github.com/GwtMaterialDesign/gwt-material) keretrendszer alkotják.

# A mobil Web rendszer áttekintése
## Magas nézet
A mobil Web alkalmazás rendszer modulárisan épül fel. A rendszer alapját a szerver modul (hw-gae-server) képezi, amely a GCP Appengine futtató környezetében fut. A felhasználók által megtapasztalható kliens modulok (hw-gae-client_XXX) az egyes szakmai Web appokat testesítik meg. A Web appok Single Page Application-ok ([SPA](http://singlepageappbook.com/goal.html)), amelyek a megosztott modulon keresztül kommunikálnak a szerver modullal.  
![Magas nézet](https://github.com/LetsCloud/hw-gae/blob/master/wiki/images/Magas%20n%C3%A9zet.png)
x