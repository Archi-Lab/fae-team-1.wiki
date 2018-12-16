![sebastian_gauder](https://user-images.githubusercontent.com/44506121/50055732-0e93ee80-0153-11e9-8bcb-366324a42a63.png)

---

### Frage: Was ist daran schlecht eine MS-Architektur zu haben, die nur aus synchronen aufrufen besteht?
### Problem 1: Widerstandsfähigkeit ist nicht so hoch 
--> es herrscht eine mangelnde Widerstandsfähigkeit
* Ein Request kommt über das Gateway rein und irgendein Service ist primär dafür verantwortlich und hat nicht alle Daten und das Know-how diesen Request zu beantworten 
* Dadurch wird das Request an weitere Services weitergegeben (die einen Subrequest machen können)
* Je verzweigter man es macht, desto wahrscheinlicher ist es, dass irgendein Service mal nicht antworten kann, weil:
  * Gerade ein Back im System ist
  * Die Datenbank gerade platt ist 
* Heißt, wenn ein Teil der Services nicht funktioniert, kann der gesamte Request nicht beantwortet werden 

### Die nachfolgenden Möglichkeiten können die Folgen etwas abschwächen
* Wiederholungen (kann sein, dass es für den Moment nicht funktioniert hat und beim nächsten Durchlauf funktioniert es wieder) 
* Verkürzung der Timeouts
--> Je länger die Timeouts sind, desto größer wird das Problem, wenn nicht geantwortet wird  
* Fallbacks für Timeouts (wichtig für den Fall, dass Timeout eintritt) z.B. Meldung die Angezeigt wird, dass etwas nicht funktioniert hat und man es zu einem späteren Zeitpunkt nochmal versuchen soll
* Circuit Breaker: bekommt Ausfälle zeitnah bzw. frühzeitig mit 

### Problem 2:  Kettenbildung 
* Es ist in performant Ketten zu bilden
* durch die Kettenbildung können die Laufzeiten der einzelnen Aufrufe zusammenaddiert werden

### Dinge die dagegen helfen können: 
* Parallelisierung
* Caching 

Wichtig: Das sind alles keine Ansätze, mit denen die einzelnen Probleme gelöst werden können

### Was kann man gegen die Probleme tun?
--> Beste Lösung wäre: “having data before needing data”
* Man hat die Daten schon da und muss nicht „rumlaufen“ und die Daten einsammeln bei anderen Services 
* Nun ist es aber nicht so, Jeder hat seine eigenen Daten mit seiner eigenen Domäne und wenn man die Daten haben möchte, dann muss man nachfragen 
* Funktioniert so nicht 

### Lösung dazu ist: Eventing 
* Ziel von Eventing ist es, mehr Performance und Stabilität zu schaffen 

### Datenbank-Replikation sorgt dafür, dass die Daten von den einzelnen Services geholt werden können
* Hierdurch wird die REST-Schnittstelle nicht von den Services aufgerufen (um Daten holen zu können)
* Bevor ein Request kommt, stattet sich die DB-Replikation mit allen Daten der Services aus
* Die Daten werden in eine eigene Datenbank geschrieben
--> Vorteil: durch die DB-Replikation, wenn ein Service mal ausfallen sollte, dann hat man die Daten in der eigenen Datenhaltung/Datenbank  (Datenhaltung = verschiedene lokale Datenbanken) --> Unabhängigkeit vom Service (Wenn der Service ausfällt, kann trotzdem weiter gearbeitet werden) 
* Wenn ein Request reinkommen sollte, dann kann direkt auf die eigene DB zugreifen werden und es muss nicht von einem anderen Service die DB aufgerufen werden 

### Event

* Ein Event ist eine Repräsentation von etwas, was in der Vergangenheit in der Domäne stattgefunden hat 
* Es ist ein Fakt, welches schon passiert ist 
* Ein Event besitzt neben seinen Entitätsdaten einen veränderlichen Zustand (Zustandsänderung z.B. Create, Update, Delete)
* Ist kein rein technischer Begriff, diesen versteht auch die Fachabteilung 
* Es gibt verschiedene Formen um Events darzustellen (z.B. in JSON)

### Event - Bestandteile 
* ID: Identifizierer (um Jedes Event von anderen Events unterschieden zu können)
* Key: steht der PK der Entität drin, über die ich informieren möchte (z.B. beim Kunden wäre es die Kunden-ID) 
* Version: Wichtig, um Events vom gleichen Typ und Key in eine richtige Reihenfolge bringen zu können
* Time: Zeitstempel, sagt aus, wann das Event aufgetaucht ist  
* Type: Was mit der Entität passiert ist (z.B. DVP erstellt)
* Payload: Da steht drin, was sich an der Entität verändert hat --> Hier wird die komplette Entität übermittelt und nicht nur die Änderung

### „Don’t repeat yourself“
* Gilt bei den Mircroservice-Architekturen i.d.R. nicht mehr
* Z.B. ist es in Ordnung Daten von anderen Systemen zu kopieren 
* Dadurch herrscht eine Unabhängigkeit zum System  

### Events sind als Teil einer API anzusehen 
--> Verschiedene Regeln beim Eventing 
* Events müssen in sich geschlossen („self contained“) sein 
* Bei Events werden nur Fakten publiziert (beim Publikationsservice)
* Erst nachdem ein Miroservice den Datensatz des Events persistiert hat, sollte committed werden
--> Sonst kann es dazu kommen, dass der Datensatz im Fehlerfall für den Micorservice verloren geht 
* Jedes Event muss transaktional vollständig verarbeitet werden 

### Gründe gegen die Nutzung von Eventing 
* Eventing kann immer nur GET-Operationen ersetzen (keine Daten-Manipulationen vornehmbar)
* Für die Client-Kommunikation wird immer noch die REST-Schnittstelle benötigt
* Bei zeitkritischen Datenflüssen ist Eventing auch nicht zu empfehlen, da keine „eventual consistency“ vorhanden ist 

* Faustregel: Bei schnellen UI-Interaktionen (z.B. mit dem Kunden) sollte man vorsichtig mit dem Einsatz von Events sein

### Apache Kafka 
* Kafka wird zum Erstellen von Echtzeit-Datenpipelines und Streaming-Apps verwendet
* Es ist horizontal skalierbar, fehlertolerant und schnell 
* Open-Source-Stream-Verarbeitungsplattform (ist in Scala und Java geschrieben)
* Plattform mit hohem Durchsatz und geringer Latenz für Echtzeitdatenströme
* Bietet 4 APIs: Producer, Consumer, Stream, Connect

* REWE nutzt die Producer- und Consumer-APIs
  * Producer: Irgendeine Nachricht wird auf eine queue gelegt 
  * Consumer: Irgendeine  Nachricht wird herunter geholt 

### Topic in Kaftka 
* Ein Topic basiert aus mehreren Partitionen 
* Daten, die produziert werden, werden auf einer der Partitionen abgelegt 
* Partitionierer sorgt dafür, dass gleiche Keys werden auf gleiche Partitionen gelegt 
* Stellt sicher, dass: Eine Identität liegt immer auf einer Partition 

### Fehlertoleranz in Kafka 
Man kann Kopien von Partitionen in den einzelnen Brokern anlegen. Wenn mal ein Broker ausfallen sollte, dann geht die Partition nicht verloren 


### Consumer Groups
* Die consumer groups entstehen durch die Consumer 
* Zookeeper sorgt dafür, dass Jede Partition einem Consumer zugeordnet wird

### Log Compaction
* Es wird nur die aktuellste Version einer Entität beibehalten
* Es ist kein zeitlicher Zugriff auf die Daten vorhanden (Daten können jederzeit geholt werden)
* Es gibt einen kleineren Festplattenspeicher und ein schnelles Nachlesen

### Wie lässt sich produktiv ein Producer schreiben? 
Folgende Aspekte sind zu beachten:
* Es muss einen Kontext geben, der eine Identität produziert 
* Producer müssen eine korrekte Transaktionsabwicklung sicherstellen
* Hierbei gibt es drei Datenbanken: 
  * Entity-Repository (Service hat seine Daten da drin)
  * Event-Repository (Rohzustand liegen die Events drin, die man später an Kafka verschicken möchte) 
  * Published Version Repository (Das Event x wurde schon mal mit dem Key 1 veröffentlicht)

### Source Code
Kopien machen, damit man keine Abhängigkeiten hat 

### Wie lässt sich produktiv ein Consumer schreiben? 
Folgende Aspekte sind zu beachten:
* Nachrichten sollen idempotent verarbeitet werden (Wenn z.B. Events 2x ankommen, dann die Applikation nach dem 2.Event genau im selben Zustand sein, wie nach dem 1.Event)
* Consumer muss in der Lage sein, nochmal alles neu zu konsumieren 
* Es kann ein Error-Repository gebaut werden 
--> Da, beim Konsumieren können zwei Sorten von Fehler passieren 
* 1. Temporärer Fehler
  * Man kann in die DB gerade nicht reinschreiben 
  * Hierbei hat man etwas Konsumiert aber kann es nicht persistieren 
  * Bei diesem Problem wird der Consumer gestoppt und es wird eine gewisse Zeit abgewartet (z.B. 1 Minute) ob die Infrastruktur wieder in Ordnung ist 
* 2. Unerwarteter Fehler
  * Es kann sein, dass man das Topic nicht lesen kann (z.B. aufgrund der Semantik oder Syntax)
  * Die Events, die nicht bearbeitet werden können, werden in das Error-Repository gelegt und die Fehler werden in dieser DB behoben und wieder herausgenommen. Hierbei gehen die Daten nicht verloren  
* Es gibt drei Datenbanken: 
  * Entity-Repository
  * Published Version Repository
  * Error-Repository




