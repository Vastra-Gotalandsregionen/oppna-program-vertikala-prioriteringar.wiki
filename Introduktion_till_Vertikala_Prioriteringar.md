


# Introduktion 

https://oppna-program-vertikala-prioriteringar.googlecode.com/svn/wiki/images/start-screen.png

Vertikala Prioriteringar ?r en webbapplikation som ska st?dja Medicinska prioriteringar inom v?rden. Sektorsr?den, sakkunniga inom avgr?nsade v?rdomr?den (exempelvis infektion eller Barn- ungdompsykiatri), som utf?r prioriteringarna kan logga in p? portalen och l?gga till/?ndra/publicera prioriteringsunderlagen. 

Ett arbetsfl?de g?r det m?jligt att dela upp ansvaret, en mindre grupp kan l?gga in f?rslag p? ?ndring i systemet som sedan godk?nns f?r publicering gemensamt i sektorsr?det. Publicering inneb?r att dokumentationen m?rks som godk?nd, att uppgifterna bed?mts som fullst?ndiga. Efter det kan ?ven anv?ndare utan specifika r?ttigheter till systemet g? in och l?sa materialet.

Anv?ndarnas r?ttigheter och deras medlemskap till vissa prioriteringsr?d styr vilken data de kan se och ?ndra i systemet. Administrationen av anv?ndare sk?ts av administrat?rer genom gui:t i applikationen.

# Medicinska prioriteringar 
Prioriteringar inom en viss medicinsk specialitet, till exempel val av behandling f?r en enskild patient eller att behandla en patient f?re en annan kallas vertikala medicinska prioriteringar. Dessa prioriteringar g?rs av personalen i h?lso- och sjukv?rden.

I V?stra G?talandsregionen har de medicinska sektorsr?den utarbetat prioriteringar inom de medicinska specialiteterna. Detta har gjorts p? ett systematiskt s?tt utifr?n samma grundl?ggande principer. Dessa medicinska prioriteringar har b?rjat till?mpas i v?rden.

Riksdagens fyra prioriteringsgrunder och den etiska plattformen ligger till grund f?r arbetet. Ut?ver detta ing?r f?ljande uppgifter och principer i de medicinska prioriteringarna.

## Symtom/diagnos 
  * Angel?genhetsgrad utifr?n patientens tillst?nd
  * Typ av ?tg?rd, till exempel operation eller medicinsk behandling
  * ?tg?rdens effekt, nytta och eventuell risk f?r patienten
  * Evidens; vetenskapliga bel?gg f?r effekt
  * ?tg?rdens nytta i relation till kostnaden; h?lsoekonomisk v?rdering
  * Medicinsk acceptabel v?ntetid (antal veckor) till bes?k eller behandling
  * V?rdniv? - egenv?rd, prim?rv?rd, l?nssjukv?rd, h?gspecialsiserad v?rd

Resultatet av denna process ?r f?rteckningar d?r respektive medicinsk specialitet har dokumenterat sina prioriteringar. Klicka i det gr? f?ltet till v?nster f?r prioriteringarna inom varje medicinsk specialitet.


# Teknisk ?versikt 
Vertikala prioriteringar ?r implementerad som en webbapplikation med hj?lp av Spring MVC. Anv?ndargr?nssnittet ?r utvecklat f?r att fungera i de senare versionerna av Chrome, Firefox och Internet Explorer samt i Internet Explorer 7 (som f?r n?rvarande ?r standard i m?lorganisationen). 

I enlighet med ?vriga webb-baserade system inom VGR ?r inte VP beroende av att anv?ndaren har JavaScript p?slaget. Gr?nssnittet tillf?rs extra funktionalitet om man har det p? men det ?r inte n?dv?ndigt f?r att kunna s?ka och se den inlagda informationen. Skriptkod som finns baseras p? Javascript-ramverket YUI3, vilket borgar f?r att koden ska kunna k?ras i flera olika webbl?sarimplementationer. 

Applikationen k?rs i en Apache Tomcat webbserver. Inga specifika beroenden finns till denna driftmilj?. Applikationen kan f?rmodligen k?ras i vilken annan Java/Webb-milj? som helst.

Inmatad data lagras i en relationsdatabas. I nul?get drivs b?de utvecklingsmaskiner och skarp milj? av PostgreSQL installationer. Anslutning till databasen g?rs med Hibernate och JPA som programmeringsinterface. Alla fr?gor som skickas ifr?n applikationen har gjorts i JPQL. De h?r ramverken och standarderna g?r det l?tt att byta databassystem i framtiden.

## Starta en egen VP-server 
F?r att starta en egen instans av Vertikala Prioriteringar genomf?r steg 0-4 nedan:
  0, Ladda hem k?llkod.
Anv?nd en subversionklient f?r att ladda ned k?llkoden lokalt. Se 'Source'-fliken p? projektets sida.
  1, Konfigurera databaskoppling.
Skapa/?ndra properties-filerna security.properties och datasource.properties under biblioteket
/oppna-program-vertikala-prioriteringar\trunk\core-bc\modules\web\src\main\resources\
'security.properties' inneh?ller l?senord och anv?ndare f?r anslutningen till databasen. 
<code>
database.user=scott
database.password=tiger
</code>
Exempelvis.
'datasource.properties' h?ller andra uppgifter om databaskopplingen och konfiguration av Hibernate och JPA. 

<code>
database.driver=org.postgresql.Driver
database.url=jdbc:postgresql:vertikala_prioriteringar
hibernate.database.showsql=false
hibernate.vendor.generateDdl=true
hibernate.vendor.databasePlatform=org.hibernate.dialect.PostgreSQLDialect
hibernate.vendor.database=POSTGRESQL
</code>
(Exemplet ?r f?r en databas som k?rs med PostgreSQL RDBMS)

F?rsta g?ngen som applikationen k?rs mot databasen ?r det viktigt att nyckel/v?rde hibernate.vendor.generateDdl=true ?r med. Inst?llningen f?r Hibernate att automatiskt skapa upp databasens tabeller och relationer.

  2, Bygg projektet.
Anv?nd Maven-kommando <code> mvn clean install -Pprod </code>.

  3, Tillf?r JDBC-implementation till driftmilj?n.
Kopiera in JAR-fil som h?ller databasens JDBC-klasser under webbserverns milj?bibliotek. I Apache Tomcat ?r detta  [ APACHE_HOME ]  ( APACHE_HOME ) /lib (detta f?r att inte binda applikationsbygget i sig sj?lvt h?rt mot en specifik drivrutin). 
 
  4, Drifts?ttning.
Drifts?tt war-filen som byggdes i steg 2. I Apache Tomcat kopieras filen in under webbapps-katalogen.

## Databas-schema 
https://oppna-program-vertikala-prioriteringar.googlecode.com/svn/wiki/images/schema.png