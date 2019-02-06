<img width="795" alt="bildschirmfoto 2018-12-02 um 13 27 23" src="https://user-images.githubusercontent.com/44506121/49339774-f0000480-f636-11e8-9570-e92a7791d160.png">


---
# Teamzusammensetzung 
* Bei der Teamzusammensetzung ist es wichtig, auf die Stärken der einzelnen Teammitglieder zu achten, damit in einem Team jeder Bereich durch einen „experten“ abgedeckt werden kann
* Jedes Teammitglied soll Grundlegende Kenntnisse in anderen Bereichen (z.B. Test, Datankanen) aufweisen, wo dieser nicht als Experte fungiert 

# Domänen
* Es gibt wichtige und weniger wichtige Domänen
* Die Core-Domänen bilden das Kerngeschäft ab, damit kann ein Mehrwert gegenüber den Wettbewerbern geschaffen werden.  Die Supportive Domänen sind notwendig, um die Prozesse der Core Domain zu unterstützen und die Genetic Domains stellen lediglich Basisfunktionalitäten bereit 

Die Bildung der Subdomänen findet in kleinen Teams statt. Jede Entscheidung wird nicht in großen Gruppen diskutiert, da so viel Zeit verloren ginge. Es reicht in dem Meisten Fällen nicht aus lediglich horizontale Schnitte vorzunehmen, es müssen auch vertikale Schnitte vorgenommen werden. 

# Design Goals
* Die Design goals umfassen die Dezentralisierung und die vertikalen Grenzen als Grundprinzipien

# Architektur-Prinzipien
* Es gibt Architektur-Prinzipien, die kaum zur Diskussion zugelassen sind. 
### Autonomy 
* Teams sollen autonom unterwegs sein, jedoch bedeutetet Autonomie nicht gleich Anarchie. Teams sollen Dinge tun ohne beeinflusst zu werden, jedoch können Teams auch nicht das Tun was Sie wollen. 
* Es soll möglich sein, die Software Teamunabhängig deploybar sein
* Services sollten widerständig gebaut werden, wenn ein Service nicht mehr nicht funktioniert, dann sollen die anderen Services nicht betroffen sein und weiterhin funktionieren 
* Jedes Team kann entscheiden welche Programmiersprache man verwendet (Man kann es von Service zu Service unterscheiden)

Es gibt keine gemeinsame Datenbank, jedes Service hat seine eigene DB mit einer eigenen Datenbankstruktur. Jeder Service ist dementsprechend auch nur dafür verantwortlich (Jedes Team kann frei wählen, welche Datenbank es nutzen möchte).

### Automatisierung 
* Die einzelnen Services müssen horizontal skalierbar sein. Es sollten dabei mindestens zwei Instanzen der Services zu Testen/Deployen, da Fehler in den meisten Fällen erst dann zum Vorschein kommen
* Es wird ein semantisches Monitoring eingesetzt, um zu sehen, ob die gesamte Plattform korrekt funktioniert

### Kommunikation
* Die einzelnen Services sollen gar nicht bzw. möglichst gering miteinander Kommunizieren
* Die API eines Dienstes folgt dem REST-Paradigma

# Guides
Bei der Softwareentwicklung findet eine Aufteilung in MUST, SHOULD und CAN statt. Bei den MUSTs müssen die Anforderungen so umgesetzt werden, wie diese vorgeschrieben wurden. Bei den SHOULDs sollten die Anforderungen i.d.R. so umgesetzt werden wie vorgegeben, jedoch können Gegenvorschläge eingebracht werden und bei den CANs wird dem Team empfohlen es so wie vorgegeben umzusetzen, jedoch kann das Team hierbei selbst entscheiden, ob es dem folgt oder einen anderen Ansatz verfolgt. 

# Apache Kafka für Events
* Events sind nur für die interne Kommunikation zwischen Microservices gedacht
* Die Kommunikation per Events ist Asynchron
* Falls Daten eines Microservices geändert werden und dieser für diese Entity zuständig ist, publiziert der Microservices immer das Objekt mit allen Attributen.
  * Durch das publizieren ganzer Objekte kann Apache Kafka das Log und die darin befindlichen Objekte anhand deren ID’s zusammenführen
# Api Gateways
* Das Gateway ist in 3 Kategorien für die Kommunikation zu den verschiedenen Clients unterteilt:
  * Terminalgateway (Interne Kommunikation zwischen Servern)
  * UI-Gateway
  * Mobile/API-Gateway
* Oberflächen der Clients werden dynamisch im Gateway aus den verschiedenen Microservices zusammengesetzt. 

![bild2](https://user-images.githubusercontent.com/44501091/49283200-6e22a680-f491-11e8-8ffc-198a98727df0.png)


# Sonstiges 

Jeder, der an der Entwicklung eines Produktes beteiligt ist, soll an einen Tisch gebracht werden. Dies ist wichtig, um gemeinsam darüber zu reden, was gebraucht wird und warum es gebraucht wird. Die Gemeinsame Sprache sorgt dafür, dass keine Missverständnisse der Anforderungen entstehen können.

Jeder Service soll über alle Daten verfügen, die es für die Aufgabenbewältigung bzw. Aufgabenrealisierung benötigt. Andere Services sollen für die Datenabfrage nicht mit einbezogen werden. 

# Quelle 
 https://speakerdeck.com/rattakresch/a-competitive-food-retail-architecture-with-microser-vices (aufgerufen am: 25.11.2019). 