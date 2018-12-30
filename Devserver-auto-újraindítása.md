A [Cloud SDK alapú Apache Maven App Engine Plugin](https://cloud.google.com/appengine/docs/standard/java/tools/using-maven) emulálja a fejlesztéshez szüksége Google App Engine felhős platformot.

Volt időszak, amikor minden előzetes beállítás nélkül a szerveroldali kód módosítását követően automatikusan újraindult a fejlesztői szerver. Valamely verzióváltást követően:
* Maven App Engine Plugin (1.3.2)
* [App Engine Cloud SDK](https://cloud.google.com/appengine/docs/standard/java/download?hl=hu) (1.9.70)
* [Spring Framework](https://spring.io/projects/spring-framework) (5.1.3.RELEASE)

megszűnt a fent említett hasznos funkció, ami az alábbi maven plugin beállítással újra működésbe lépet.
```XML
<properties>
   <gcd.backing.store-directory>
      ${project.parent.basedir}/${server-artifactId}/appengine-generated/local_db.bin
   </gcd.backing.store-directory>
</properties>

<plugin>
   <groupId>com.google.cloud.tools</groupId>
   <artifactId>appengine-maven-plugin</artifactId>
   <version>${appengine-maven-plugin.version}</version>
   <configuration>
      <automaticRestart>true</automaticRestart>
      <jvmFlags>
         <jvmFlag>
            -Dappengine.fullscan.seconds=5
         </jvmFlag>
         <jvmFlag>
            -Ddatastore.backing_store=${gcd.backing.store-directory}
         </jvmFlag>
      </jvmFlags>
   </configuration>
</plugin>
```


