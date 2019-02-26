<img width="679" alt="gastvortrag_oliver_gierke" src="https://user-images.githubusercontent.com/44501091/47963469-2c871300-e02d-11e8-86da-39dc14e45698.png">

---

## Was ist Rest?
* REST = Representational State Transfer (läuft i.d.R. über HTTP)
* Entwicklung von REST geht aus dem HTTP-Protokoll heraus (REST findet oft Anwendung im Internet)
* Roy Thomas Fielding: hat am HTTP-Protokoll mitgearbeitet (Deswegen gibt es sehr viele Parallelen und Überschneidungen mit dem HTTP-Protokoll) 
* REST ist eine Möglichkeit, Kommunikation zwischen Microservices zu ermöglichen.

## Wie funktioniert REST?
* Es gibt eine Vielzahl von Ressourcen, die über URIs identifiziert werden. URI steht für Uniform Resource Identifier und identifiziert eine Ressource global eindeutig. Folglich sind URLs praktisch dasselbe wie URIs.
* Die Ressourcen können über eine feste Menge von Methoden manipuliert werden. Bei HTTP sind das beispielsweise GET für die Abfrage der Ressourcen, PUT für das Ablegen, und DELETE für das Löschen einer Ressource.
* Für eine Ressource kann es unterschiedliche Repräsentationen geben beispielsweise PDF, XML, HTML, JSON.
* Eine Ressource selbst wird niemals direkt an den Aufrufer übergeben. Es wird lediglich eine Repräsentation der Ressource übertragen. 
* Das HTTP Protokoll unterstützt Content Negotiation. So kann der der Client festlegen, welche Datenrepräsentation er verarbeiten kann.
* REST ist zustandslos. Das heißt, dass der Server keinen Kontext über die Interaktion mit dem Aufrufer verwaltet. Daraus folgt ebenfalls, dass der Zustand einer Ressource ausschließlich auf dem Server verwaltet wird.
* Kommunikation über das HTTP-Protokoll ist Synchron (zyklisch: Request -> Ressource). Folglich funktioniert eine REST-API im Grunde auch Synchron (Ausnahme: REST-APIs können auch explizit asynchron implementiert werden).

## Was ist HATEOAS (Hypermedia as the Engine of Application State)?
* Bei HATEOAS werden die Beziehungen zwischen den Ressourcen durch Links modelliert.
* So können Links auf andere Microservices verweisen, sodass eine Integration der Logik verschiedener Microservices möglich wird.
* Im Idealfall muss der Client nur die Grundlagen von HATEOAS verstehen und kann durch die Links zu beliebigen Daten in innerhalb des Microservice-Systems navigieren, ohne dass eine komplexe Logik im Client implementiert werden muss. 
* Ziel ist es, die Geschäftslogik im Server zu halten und möglichst wenig der Logik im Client. Dadurch kann die Kopplung zwischen Client und Server reduziert werden, was zum Vorteil hat, dass Änderungen an der API mit geringerem Aufwand implementiert werden können. 
* In Bezug auf Hypermedia sollte die Komplexität von Entscheidungen in den Clients darauf reduziert werden, ob ein Link innerhalb der Ressource vorhanden ist oder nicht.

## Was ist HAL?
* HATEOAS ist ein Konzept.
* HAL ist eine Möglichkeit zur Implementierung dieses Konzeptes
* HAL ist ein Standard, der besagt, wie die Links auf andere Dokumente in einem JSON-Dokument enthalten sein sollen.

## Hypermedia basierende Systeme Vs. nicht Hypermedia basierende Systeme:
1) Bei Hypermedia ist das Domänenwissen im Client geringer. 
2) Bei Hypermedia ist das Wissen über komplexe Protokolle im Client größer.
3) Bei Hypermedia ist die Kopplung zwischen Client und Server geringer.

## Die verschiedenen REST-API-"Level":
![richardson-maturity-model](https://user-images.githubusercontent.com/44501091/53298424-2b713000-382e-11e9-8dfc-a1c6503e10f8.jpg)

**Abbildung: Richardson Maturity Model**        

## Quellen
Abbildung - Richardson Maturity Model: https://restfulapi.net/richardson-maturity-model/

https://speakerdeck.com/olivergierke/rest-beyond-the-obvious-api-design-for-ever-evolving-systems
https://speakerdeck.com/olivergierke/ddd-and-rest-domain-driven-apis-for-the-web-5 https://speakerdeck.com/olivergierke/refactoring-to-a-system-of-systems https://speakerdeck.com/olivergierke/fundamental-domain-driven-design-for-microservices-2
