![gastvortrag_2018_11_30_container execution environment_accso_axel_burghof_2018_11_13](https://user-images.githubusercontent.com/44506121/49339795-1e7ddf80-f637-11e8-8e04-e96a3cd579be.png)

---
###  Infrastruktur im allgemein 
Die Infrastruktur stellt ein zentrales Thema dar, da ohne diese nichts läuft. 
Die Infrastruktur ist für MSs wie für Menschen die Luft zum Atmen. Der Hintergedanke bei MSs ist, dass man diese gut Skalieren kann und das man die Infrastruktur nach Bedarf einsetzen kann. Dabei ist die Infrastruktur an zwei Stellen wesentlich für die Entwicklung von MSs, und zwar im Bereich der Entwicklung und im Betrieb. 

Die Infrastruktur setzt sich aus verschiedenen Bereichen zusammen. Zu diesen zählen: die Hardware, die Software und die Operation Services


### Infrastructure – Entwicklung
Die Infrastruktur hat sich im Laufe der Zeit weiterentwickelt. Dabei gibt es verschiedene Stufen, die sich von 1 bis 6 erstrecken. 

* Stufen 1-3: Sind on Demand (Auf Knopfdruck bekomme ich das was ich brauche und zahle auch nur dafür was ich brauche)
* Stufen 4-6: Sind on Premises (Der Lizenznehmer (Kunde) kauft oder mietet Software und betreibt diese unter eigener Verantwortung im eigenen Rechenzentrum) 

* Stufe 1: Bare Metal - Hardware (Software läuft direkt auf dedizierte Maschine)
* Stufe 2: Virtual machines (VMs) Schneller in der Lage gewesen, zu einer Software gewisse Kapazität zu bekommen (bessere Skalierbarkeit)
* Stufe 3:  IaaS (Infrastructure as a Service), PaaS (Platform as a Service), SaaS
* Stufe 4: (virtual) private / hybrid cloud (Cloud: Sofort verfügbar)
  * Im Vergleich zu Stufe drei haben wir jetzt mehr Automatisierung und andere    Bezahlmodelle (Volumen etc.)
* Stufe 5: Container (Virtualisierungstechnik, die wie eine Anwendung funktioniert. Man kann einen Container genauso schnell starten wie eine Applikation)
  * Applikation schnell starten und stoppen können
  * Abgeschirmtheit einer VM (Eigene Umgebung)
* Stufe 6: Orchestrated Cluster: Man kann definieren aus welchem Cluster die Anwendung besteht (Wichtig, um viel Produktionsbetrieb im Internet abfangen zu können)

### Containers / Docker 
* Ein Container stellt eine Hardware für mehrere Maschinen dar, dabei hat jede VM ein eigenes Betriebssystem 
* Es muss kein Betriebssystem hochfahren werden, um einen Container zu starten 
* Beim Docker lassen sich Anwendungen in Containern ausführen 
* In einem Container ist ein Prozess möglich. Ein Prozessbaum kann bei Containern beschrieben werden (Einschränkung gegenüber den VMen) 
* Beim Docker Image können Prozesse beschrieben bzw. gebaut werden 
* Ein Image ist eine Datei und der Container ist ein Prozess 
* Docker ist als ein Produkt anzusehen, welches es einfach zugänglich macht Container zu nutzen 
* Images sollten sowohl in der Testumgebung als auch in der Entwicklung laufen 
* Jeder Container führt genau eine Applikation bzw. einen Prozess aus 
  * Es gibt beispielsweise einen Container für die DB
* Es gibt auch alternativen zu Dockern wie: Rocket, LXD und Windows Container 
* Container / Docker werden in verschiedenen Bereichen genutzt, wie z.B. in der Entwicklung, in der Produktion und für Microservices

Trade off: Container sind sehr effizient, VMs sind dafür deutlich flexibler

### DevOps
Beim DevOps arbeiten der Betrieb und die Entwickler zusammen. Dabei wird anhand eines Kreislaufs, welches sich aus verschiedenen Bereichen (Planen, Erstellen, Kontinuierliche Integration, Bereitstellen, Betreiben und kontinuierliches Feedback) zusammensetzt vorangegangen bzw. dieser wird Schritt für Schritt abgearbeitet.  

### Orchestration & Service discovery
Eine Automatische Skalierung je nach Last ist notwendig, um Services in beliebiger Zahl auf verschiedenen Maschinen laufen zu lassen. Bei der Container Orchestrierung können mehrere Services an einem Stück betrieben werden. Dabei bieten sich zur Orchestrierung beispielsweise Kubernetes, Docker Compose oder Docker Swarm an. Kubernetes ist unabhängig von Technologien und Anbietern nutzbar und dadurch kann eine schnelle Automatisierung erfolgen. Beim Docker Compose kann auf einer einzigen Maschine deployed werden. Docker Swarm hingegen, erlaubt dies für mehrere Maschinen. 

### Empfehlung zur Containerisierung
Einen Container pro Mircroservice anlegen, um die Microservices gut skalieren zu können und für jeden Microservice eine eigene Datenbank anlegen, um Unabhängigkeit gewährleisten zu können. 

### Sonstiges 
Bei Service-Aufrufen sollte Idempotenz berücksichtigt werden.
Service discovery ist das Problem und Serive mesh ist der aktuelle Stand der Lösung.

### Quelle 
https://www.archi-lab.io/x/BgJa  




