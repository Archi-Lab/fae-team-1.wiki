## RESTBucks Beispiel
<img width="1197" alt="restbucks" src="https://user-images.githubusercontent.com/44506121/48059933-c5976480-e1ba-11e8-8184-e663e156a2c1.png">

**Abbildung: Beispiel RESTBucks**

### Vorgehensweise 
Initial haben wir im Plenum das Beispiel Restbucks aus dem Vortrag REST Beyond the Obvious von Oliver Gerke analysiert und die vorgestellte "URI-Tabelle" betrachtet.
Anschließend haben wir exemplarisch Use Cases betrachtet und diese in die fachlichen Vorgangsschritte zergliedert und wiederum in eine Reihenfolgebeziehung gebracht. Auf Grundlage dessen haben wir dann unsere eigene "URI-Tabelle" abgeleitet. 

### Diskussion
* In unserem Nutzungskonzept gibt es keine konkreten Reihenfolgebeziehungen zwischen den fachlichen Geschäftsprozessen.

* Heißt, die Fachprozesse im engeren Sinne bestehen nur aus einem bzw. einigen wenigen Vorgangsschritten. Dies fußt auf der Tatsache, dass in der Domäne „Ungewöhnliche Route draußen“ hauptsächlich Routen, Orte und Historische Lokationen verwaltet werden. Hierbei handelt es sich also primär um CRUD ähnliche Operationen.

* Darüber hinaus haben wir uns gegen die Erstellung von URIs beispielsweise für das Value Object Lokation entschieden, da der Zugriff über die URIs der Aggregates Ort und Route erfolgen kann.

### Mögliche Use Cases

Die Bezugsperson Dieter (mit der ID 251619) möchte die Route Weg zum Stadtpark der DVP Max editieren:
1. Gib mir eine Liste aller DVPs die der Bezugsperson zugeordnet sind
2. (Gib mir die DVP Max)
3. Gib mir eine Liste aller Routen die der DVP Max zugeordnet ist
4. (Gib mir die Route Weg zum Stadtpark)
5. Ändere die Route Weg zum Stadtpark


### Entscheidung
| Methode | Resource Type | URI | Aktion | Erläuterung | HAL-Links |
|---------|---------------|---------------------------------|-------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------|
| GET | ReadDVP | /dvp/{dvpId} | DVP Abfragen | Liefert die durch die ID referenzierte DVP | <ul><li>CreateRoute</li><li>ReadRouten</li><li>CreateOrt</li><li>ReadOrte</li><li>ReadLokationHistorie</li><ul> |
|  |  |  |  |  |  |
| POST | CreateRoute | /routen/dvp/{dvpId} | Route für DVP Anlegen | Neue Route für die durch die ID referenzierte DVP anlegen | <ul><li>ReadRoute</li><ul> |
| GET | ReadRouten | /routen/dvp/{dvpId} | Routen für DVP Abfragen | Liefert eine Liste aller Routen, die der DVP mit der spezifizierten ID zugeordnet sind | <ul><li>ReadRoute</li><ul> |
| GET | ReadRoute | /routen/{routenId} | Route Abfragen | Liefert die Route mit der spezifizierten ID | <ul><li>UpdateRoute</li><li>DeleteRoute</li><ul> |
| PUT | UpdateRoute | /routen/{routenId} | Route Updaten | Ändere die Route mit der spezifizierten ID | <ul><li>ReadRoute </li><ul> |
| DELETE | DeleteRoute | /routen/{routenId} | Route Löschen | Lösche die Route mit der spezifizierten ID |  |
|  |  |  |  |  |  |
| POST | CreateOrt | /orte/dvp/{dvpId} | Ort für DVP Erstellen | Neuen Ort für die durch die ID referenzierte DVP anlegen | <ul><li>ReadOrte </li><ul> |
| GET | ReadOrte | /orte/dvp/{dvpId} | Orte zu DVP Abfragen | Liefert eine Liste aller Orte, die der DVP mit der spezifizierten ID zugeordnet sind | <ul><li>ReadOrt </li><ul> |
| GET | ReadOrt | /orte/{ortId} | Ort Abfragen | Liefert den Ort mit der spezifizierten ID | <ul><li>UpdateOrt</li><li>DeleteOrt</li><ul> |
| PUT | UpdateOrt | /orte/{ortId} | Ort Updaten | Ändere den Ort mit der spezifizierten ID | <ul><li>ReadOrt</li><ul> |
| DELETE | DeleteOrt | /orte/{ortId} | Ort Löschen | Lösche den Ort mit der spezifizierten ID |  |

---

## Zustandsübergänge

In unserer Subdomäne existiert im Prinzip kein erwähnenswertes Szenario. Unsere APIs beschränken sich auf CRUD Funktionalität.
In der Abbildung ersichtlich der Einstiegspunkt ReadDVP und davon ausgehen alle möglichen weiteren Aktionen.

![0001](https://user-images.githubusercontent.com/44506121/50340507-8c714480-051b-11e9-9ea5-55a174ffe83d.jpg)

**Abbildung: API für MS Route/Ort**

---
## Quelle
Abbildung RESTBuck Beispiel: http://olivergierke.de/2016/04/benefits-of-hypermedia/ 