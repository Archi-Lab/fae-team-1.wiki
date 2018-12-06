<img width="795" alt="bildschirmfoto 2018-12-02 um 13 27 23" src="https://user-images.githubusercontent.com/44506121/49339774-f0000480-f636-11e8-9570-e92a7791d160.png">


---

# T-Shape Skill
* Jede benötigte Fachkompetenz soll in einem Team durch ein experten Mitglied vertreten sein.
* Trotzdem soll jedes experten Teammitglied in den anderen Bereichen ebenfalls grundlegende Kompetenzen besitzen.

![bild1](https://user-images.githubusercontent.com/44501091/49283091-1ab05880-f491-11e8-8f14-b23636958f4e.png)

# Guides für Entwickler
* Design Goal:
  * Vertikale Grenze (Customer Journey)
  * Dezentralisierung
* Guidelines sind in 3 Kategorien eingeteilt:
  * Must: z.B. Immer mindestens 2 Instanzen von jedem Micro Service starten
  * Should
  * Could

# Autonomie
* Teams sind autonom unterwegs 
* Sollen Dinge tun ohne beeinflusst zu werden 
* Software sollte unabhängig deployed werden 
* Services widerstandsfähig bauen 

Es gibt keine gemeinsame Datenbank, jedes Service hat seine eigene DB mit einer eigenen Datenbankstruktur. 
Jeder Service ist dementsprechend auch nur dafür verantwortlich. 

# Autonomie – Vorteile 
* Jedes Team kann entscheiden welche Programmiersprache man verwendet
* Team A arbeitet z.B. in Scala und Team B in Java oder spring 
  * Trotz unterschiedlicher Programmiersprachen, kann am Ende ein gemeinsames Produkt entstehen
Kommunikation 
Technik soll wenig/nicht miteinander sprechen 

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