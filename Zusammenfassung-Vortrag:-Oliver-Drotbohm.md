<img width="679" alt="gastvortrag_oliver_gierke" src="https://user-images.githubusercontent.com/44501091/47963469-2c871300-e02d-11e8-86da-39dc14e45698.png">

---

## Was ist Rest?
* REST = Representational State Transfer (läuft i.d.R. über HTTP)
* Entwicklung von REST geht aus dem HTTP-Protokoll heraus (REST findet oft Anwendung im Internet)
* Roy Thomas Fielding: hat am HTTP-Protokoll mitgearbeitet (Deswegen gibt es sehr viele Parallelen und Überschneidungen mit dem HTTP-Protokoll) 
* REST ist eine Möglichkeit, Kommunikation zwischen Microservices zu ermöglichen.

## Wie funktioniert REST?
* Es gibt eine Vielzahl von Ressourcen, die über URIs identifiziert werden. URI steht für Uniform Resource Identifier und identifiziert eine Ressource global eindeutig. Folglich sind URLs praktisch dasselbe wie URIs.
* Die Ressourcen können über eine feste Menge von Methoden manipuliert werden. Bei HTTP sind das beispielsweise GET für die Abfrage der Ressourcen, PUT für das Ablegen, und DELETE für das löschen einer Ressource.
* Für eine Ressource kann es unterschiedliche Repräsentationen geben beispielsweise PDF, XML, HTML, JSON.
* Eine Ressource selbst wird niemals direkt an den Aufrufer übergeben. Es wird lediglich eine Repräsentation der Ressource übertragen. 
* Das HTTP Protokoll unterstützt Content Negotiation. So kann der der Client festlegen, welche Datenrepräsentation er verarbeiten kann.
* REST ist zustandslos. Das heißt, dass der Server keinen Kontext über die Interaktion mit dem Aufrufer verwaltet. Daraus folgt ebenfalls, dass der Zustand einer Ressource ausschließlich auf dem Server verwaltet wird.
* Kommunikation über das HTTP-Protokoll ist Synchron (zyklisch: Request -> Resource). Folglich funktioniert eine REST-API im Grunde auch Synchron (Ausnahme: REST-APIs können auch explizit asynchron implementiert werden).

## Was ist HATEOAS (Hypermedia as the Engine of Application State)?
* Bei HATEOAS werden die Beziehungen zwischen den Ressourcen durch Links modelliert.
* So können Links auf andere Microservices verweisen, sodass eine Integration der Logik verschiedener Microservices möglich wird.
* Im Idealfall muss der Client nur die Grundlagen von HATEOAS verstehen und kann durch die Links zu beliebigen Daten in innerhalb des Microservice-Systems navigieren, ohne dass eine komplexe Logik im Client implementiert werden muss. 

## Was ist HAL?
* HATEOAS ist ein Konzept.
* HAL ist eine Möglichkeit zur Implementierung dieses Konzeptes
* HAL ist eine Standard, der besagt, wie die Links auf andere Dokumente in einem JSON-Dokument enthalten sein sollen.

## Der Rest

https://restfulapi.net/wp-content/uploads/Richardson-Maturity-Model.jpg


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