![gastvortrag_2018_11_30_container execution environment_accso_axel_burghof_2018_11_13](https://user-images.githubusercontent.com/44506121/49339795-1e7ddf80-f637-11e8-8e04-e96a3cd579be.png)

---
###  Infrastruktur im allgemein 
* Infrastruktur ist für den Microservie die Luft zum Atmen
* Monolithen brauchen weniger Infrastruktur als der Microservice 

### Infrastruktur - Hardware 
* Rechenleistung: CPU & Memory 
* Betriebssystem
* Netzwerk (Bandwidth)
* Storage: Festplattenspeicher 
* Energie & Kühlung
* Physisches Hosting 

### Infrastrukture - Software 
* Software-Stapel
* Konfiguration
* Sicherheit
* Vernetzung
* Überwachung & Warnungen 

### Infrastructure - Operations Services 
* Bereitstellung von Netzwerk etc.
* Änderungsmanagement 
* Sichern & Wiederherstellen
* Änderungen Betriebssystem etc.
* Support (24x7)

### Infrastructure – Geschichte 

* Stufen 1-3: Sind on Demand (Auf Knopfdruck bekomme ich das was ich brauche und zahle auch nur dafür was ich brauche)
* Stufen 4-6: Sind on Premises (Der Lizenznehmer (Kunde) kauft oder mietet Software und betreibt diese unter eigener Verantwortung im eigenen Rechenzentrum) 

* Stufe 1: Bare Metal - Hardware (Software läuft direkt auf dedizierte Maschine)
* Stufe 2: Virtual machines (VMs) Schneller in der Lage gewesen, zu einer Software gewisse Kapazität zu bekommen (bessere Skalierbarkeit)
* Stufe 3:  IaaS (Infrastructure as a Service), PaaS (Platform as a Service), SaaS
* Stufe 4: (virtual) private / hybrid cloud (Cloud: Sofort verfügbar)
  * Im Vergleich zu Stufe drei haben wir jetzt mehr Automatisierung und andere    Bezahlmodelle (Volumen etc.)
* Stufe 5: Container (Virtualisierungstechnik, die wie eine Anwendung funktioniert. Kann einen Container genauso schnell starten wie eine Applikation)
  * Applikation schnell starten und stoppen können
  * Abgeschirmtheit einer VM (Eigene Umgebung)
* Stufe 6: Orchestrated Cluster: Ich kann definieren aus welchem Cluster meine Anwendung besteht (Wichtig, um viel Produktionsbetrieb im Internet abfangen zu können)

### Containers / Docker 
* Ein Container stellt eine Hardware für mehrere Maschinen dar dabei hat jede VM ein eigenes Betriebssystem 
* Beim Docker lassen sich Anwendungen in Containern ausführen 
* Beim Docker Image können Prozesse beschrieben bzw. gebaut werden 
* Jeder Container führt genau eine Applikation bzw. einen Prozess aus 
* Z.B.: gibt es einen Container für die DB

### Wann benutzt man Container / Docker?
* Entwicklung 
* In der Produktion
* Für Microservices
* Wenn die App “anrechenbar” ist 

Trade off: Container sind sehr effizient, VMs sind dafür deutlich flexibler

### DevOps
* Entwicklung und Betrieb arbeiten zusammen (Betrieb sorgt z.B. für Lizenzen) 
* Kreislauf DevOps 
  * Planen 
  * Bauen
  * Kontinuerliche Integration 
  * Bereitstellen
  * Arbeiten
  * Kontunuierliches Feedback 

### Orchestration 
* Container Orchestrierung: mehrere Services können an einem Stück betrieben werden 

### Kubernetes
* Stellt ein Tool dar, um Container zu betreiben und ist unabhängig von Technologien nutzbar 
* Auf dem Weg zum Industriestandard
* hohe Skalierbarkeit: wenn von einem Container mehrere Instanzen benötigt werden, dann ist eine automatisierte Skalierung möglich
* Pro Microservice gibt es einen Pod (die unterschiedlichen Microservices einer Subdomäne gehören jeweils in einen Pod) 

### Vorteile:
* einfache Administration
* hohe Automatisierung
* Keine Kreditsperre 
* Auswahl kann getroffen werden zwischen On-Premise und einem Privaten Rechenzentrum 

### Empfehlung zur Containerisierung
Einen Container pro Mircroservice anlegen, um die Microservices gut skalieren zu können und für jeden Microservice eine eigene Datenbank anlegen, um Unabhängigkeit gewährleisten zu können. 





