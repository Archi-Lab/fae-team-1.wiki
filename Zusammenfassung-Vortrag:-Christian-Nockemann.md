### Aufgabe für Fr. 18.01.2019

Extrahieren, was für unsere Anwendung von Belang ist und Fragestellungen beantworten. 

---

<img width="1386" alt="bildschirmfoto 2019-01-23 um 14 02 18" src="https://user-images.githubusercontent.com/44506121/51608379-953ca800-1f17-11e9-9c8f-316a4a3ae72e.png">

---
### Big Ball of Mud: Was für Probleme bringt es mit sich?
* Dependency-Hölle (Angst, das was kaputt geht;das prüfen)
* Zirkuläre Abhängigkeiten
* langsame Builds und schlechte Skalierbarkeit (Kostet viel Geld, immer wieder neue Releases zu machen) 
* Fragile Software 

### Der Hauptnutzen von DDD
* Robustheit und Änderbarkeit wird verbessert (Software wird immer wieder geändert; Wettbewerbsvorteil entsteht)
* Unabhängige und cross-funktionale Teams (Grundvoraussetzung um agil arbeiten zu können)
--> Agilität

### Ist-Zustand: Gewachsene Architektur 
--> Passt nirgendswo drauf (ist sehr unübersichtlich)

### Zwischenziel: Den Tatsachen ins Auge blicken 
* 1.Schritt: Geflechte Auflösen und in einen länderbaren Zustand kommen

### Notwendige Bedingung: Grundvoraussetzungen für einen Erfolg 
* Sicherung des Betriebs muss gewährleistet sein 
* Atomare Schritte nutzen 
* Integrationstests 
* Rückwärtskompatibilität (Schrittweise machen, wenn ein atomarer schritt nicht funktioniert hat, dann muss man wieder rückschalten können) 

### Was ist zu tun, um die Zirkel zu beheben (Abhängigkeiten)? - Übergreifende Aufgabenpakete 

* Onion Architektur (fachlicher Kern, der frei ist von jeglicher Frameworklogik)  
* Strangler Pattern 
* API / Impl
* Getrennte Domänen (Was sind unsere Domänen)
* Shared Kernel rauslösen
* Neuer Technologiestack
* Extraktion des Domänenmodells
* Seperation of concerns 

### Dokumentation: Aus der Vogelperspektive 
Dokumentation muss im Voraus angelegt sein 
--> Ist-Zustand Dokumentieren, vor der Arbeit 
--> Nachschauen, mit welchen Systemen Komponente kommuniziert (in Doku rein schauen und gucken, wo man ist, was man braucht etc.) 
--> Nutzung von Strangler Patterns 
--> UML (Hierbei entsteht die Gefahr, sich in Details zu verlieren) 

---

### 1. Etappenziel: Wohl-Strukturierter Monolith
--> Fachliche Trennungen innerhalb des Monolithen schaffen

### Onion Architektur 
--> Ringe anstatt Schichten 
* Im Kern befindet sich das Domänenmodell 
* Um das Domänenmodell kommen die Domain Services 

Aufteilung in API und IMPL (Haben häufig das Problem von zirkulären Abhängigkeiten und lassen sich nicht so leicht lösen) – Abhängigkeiten entwirren 

### 2. Etapenziel: Neue Laufzeitumgebungen und getrennte Domänen
* Neuen Technologiestack aussuchen (z.B. um eine neue moderne Technologie nutzen zu können)

### Eine Domäne im Überblick - das Endergebnis 
* Wörter benutzen, die den Teilnehmern schon bekannt sind

### Sonstiges 
Vorteil von Microservices: Mehrere Teams können unabhängig voneinander entwicklen 

### Quelle 
https://www.archi-lab.io/x/nAJa