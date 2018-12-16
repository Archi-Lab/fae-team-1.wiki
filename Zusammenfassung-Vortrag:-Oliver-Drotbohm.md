### REST von A bis Z - Workshop
* REST Grundlagen
* Repräsentationsdesign
* REST Beyond the Obvious

<img width="679" alt="gastvortrag_oliver_gierke" src="https://user-images.githubusercontent.com/44501091/47963469-2c871300-e02d-11e8-86da-39dc14e45698.png">

---

### REST Grundlagen
* REST = Representational State Transfer (läuft i.d.R. über HTTP)
* Entwicklung von REST geht aus dem HTTP-Protokoll heraus (REST findet oft Anwendung im Internet)
* Roy Thomas Fielding: hat am HTTP-Protokoll mitgearbeitet (Deswegen gibt es sehr viele Parallelen und Überschneidungen mit dem HTTP-Protokoll) 
---
* In einer Domäne gibt es eine Beziehung zwischen zwei Aggregaten 
* Beziehung zwischen zwei Aggregaten kann nur bzw. sollte nur eine ID-Beziehung sein (Dies ist wichtig für Property-Änderung) 
* Über Bounded Context Grenzen hinweg referenziert man keine Aggregate

* Ressource = sämtliche Informationen. Ressourcen selbst werden niemals übertragen. Es wird immer eine Repräsentation der Ressource übertragen, entweder im JSON Format, XML-Format, HTML, etc. 
* Als Server bekommen wir nie die Ressource selbst, sondern eine Repräsentation bzw. Beschreibung des Kunden 
* Eine Ressource ist immer durch eine URI zu erreichen bzw. zu idenzifizieren, jede Ressource hat seine eigene URI (Uniform Resource Identifier)
* Bei REST sind URI die IDs 
* URIs sind komplette Blackboxen für den Client 
* Repräsentationsdesign ist ganz entscheidend: Design der Repräsentation an die Grenzen setzen 
* Je mehr Domänenwissen man durch Protokollwissen ersetzen kann, desto weniger hat man mit Änderungen zu tun

* Architektonische Einschränkungen führen positive Eigenschaften herbei:
1. Weiterentwicklungsfähigkeit der Software
2. Skalierbarkeit
3. Fehlertoleranz

* Es ist nicht das Ziel Geschäftslogik in den Client zu verschieben. Vielmehr geht es darum, kleine teile der Geschäftslogik aus dem Server ebenfalls clientseitig zu implementieren.

* Je weniger die einzelnen Systeme und Teams miteinander reden müssen, desto unabhängiger können sie sich weiterentwickeln.

* Bei der Entwicklung von Microservices ist die Weiterentwicklungsfähigkeit der APIs der Schlüssel zum Erfolg.

* Es gibt vier verschiedene API-Abstraktionsebenen:
1) Presentation
2) Process Flow --> Auf dieser Ebene sind APIs nützlich und spezifisch.
3) Domain Logic --> Auf dieser Ebene können APIs einfach durch Spring Data REST bereitgestellt werden. 
                --> Diese APIs sind wiederverwendbar, aber auch unspezifisch. 
4) Data         --> Hier handelt es sich meistens um CRUD-Operationen über HTTP bzw. JDBC.

* Je generischer eine API ist, desto größer ist Kopplung.  

* Dadurch, dass Geschäftslogik in die Clients verschoben wird, wird zugleich auch die Kopplung erhöht.  

* Hypermedia bedeutet Daten und Navigationsinformationen zugleich zur Verfügung zu stellen.

* Im Bezug auf Hypermedia sollte die Komplexität von Entscheidungen in den Clients darauf reduziert werden, ob ein Link vorhanden ist oder nicht.

* Bei Hypermedia wird das Domänenwissen im Client gegen komplexere Protokolle getauscht.

* Hypermedia basierende Systeme vs nicht Hypermedia basierende Systeme:
1) Bei Hypermedia ist das Domänenwissen im Client geringer. 
2) Bei Hypermedia ist das Wissen über komplexe Protokolle im Client größer.
3) Bei Hypermedia ist die Kopplung zwischen Client und Server geringer.        

* Man sollte versuchen implizite Konzepte explizit abzubilden (z.B.: im Bezug auf Datenvalidierung).

* REST ist nicht die Abbildung von CRUD-Operationen über HTTP!


