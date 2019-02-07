![sebastian_gauder](https://user-images.githubusercontent.com/44506121/50055732-0e93ee80-0153-11e9-8bcb-366324a42a63.png)

---
### Probleme einer MS-Architektur mit asynchronen Aufrufen 
Eine MS-Architektur zu haben, die nur aus asynchronen Aufrufen besteht, führt dazu zu folgenden Problemen: 
### 1. Widerstandsfähigkeit ist nicht so hoch 
Wenn ein Teil der Microservices nicht funktioniert, dann kann der gesamte Request nicht beantwortet werden. 
Ein verzweigter Aufbau sorgt dafür, kann dazu sorgen, dass ein MS nicht antworten kann, weil ein Back im System ist oder die Datenbank gerade platt ist

#### Abschwächung der Folgen
Anhand von Wiederholungen, Timeouts, Fallbacks oder eines Circuit Breakers können die Folgen etwas abgeschwächt werden, lösen jedoch nicht das zugrunde liegende Problem. 

### 2. Kettenbildung
Es entstehen Ketten durch Microservices. Durch die Kettenbildung können die Laufzeiten der einzelnen Aufrufe zusammenaddiert werden und dadurch wird die Performance abgesenkt. 

#### Abschwächung der Folgen 
Durch eine Parallelisierung oder durch Caching können die Folgen abgeschwächt werden. Auch dies sind jedoch keine Lösungen für das zugrunde liegende Problem. 

### Problemlösung 
Eine optimale Lösung wäre: „Having data before needing data“. Dies funktioniert jedoch nicht, da jeder seine eigenen Daten mit seiner eigenen Domäne hat. 

* Eventing bringt die Lösung. Das Ziel von Eventing ist es, mehr Performance und Stabilität zu schaffen. Anhand einer Datenbank-Replikation können die Daten von den einzelnen Services geholt werden. Hierdurch wird die REST-Schnittstelle nicht von den Services aufgerufen, um Daten holen zu können. Bevor ein Request kommt, stattet sich die DB-Replikation mit allen Daten der Services aus. 
* Die Daten werden in eine eigene Datenbank geschrieben. Dies führt zu folgendem Vorteil: Wenn ein Service mal ausfallen sollte, dann hat man die Daten in der eigenen Datenbank/Datenhaltung. Wenn ein Request reinkommen sollte, dann kann direkt auf die eigene DB zugegriffen werden und es muss nicht von einem anderen Service die DB aufgerufen werden 

### Event
* Ein Event ist eine Repäsentation von etwas, was in der Vergangenheit in der Domäne stattgefunden hat. 
* Ein Event besitz neben seinen Entitätsdaten einen veränderlichen Zustand (Zustandsänderungen z.B. CREATE, UPDATE, DELETE). 
* Es ist kein rein technischer Begriff, diesen versteht auch die Fachabteilung und es gibt verschiedene Formen um ein Event darzustellen (z.B. in JSON). 
* Events sind als Teil einer API anzusehen. 

### „Don’t repeat yourself“
* Gilt bei den Mircroservice-Architekturen i.d.R. nicht mehr
* Z.B. ist es in Ordnung Daten von anderen Systemen zu kopieren 
* Dadurch herrscht eine Unabhängigkeit zum System  
 
### Verschiedene Regeln beim Eventing 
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

### Wie lässt sich produktiv ein Consumer schreiben? 
Folgende Aspekte sind zu beachten:
* Nachrichten sollen idempotent verarbeitet werden (Wenn z.B. Events 2x ankommen, dann die Applikation nach dem 2.Event genau im selben Zustand sein, wie nach dem 1.Event)
* Consumer muss in der Lage sein, nochmal alles neu zu konsumieren 
* Es kann ein Error-Repository gebaut werden 
--> Da, beim Konsumieren können zwei Sorten von Fehler passieren 
1. Temporärer Fehler
  * Man kann in die DB gerade nicht reinschreiben 
  * Hierbei hat man etwas Konsumiert aber kann es nicht persistieren 
  * Bei diesem Problem wird der Consumer gestoppt und es wird eine gewisse Zeit abgewartet (z.B. 1 Minute) ob die Infrastruktur wieder in Ordnung ist 
2. Unerwarteter Fehler
  * Es kann sein, dass man das Topic nicht lesen kann (z.B. aufgrund der Semantik oder Syntax)
  * Die Events, die nicht bearbeitet werden können, werden in das Error-Repository gelegt und die Fehler werden in dieser DB behoben und wieder herausgenommen. Hierbei gehen die Daten nicht verloren  
* Es gibt drei Datenbanken: 
  * Entity-Repository
  * Published Version Repository
  * Error-Repository


### Sonstiges 
Im Source Code können Kopien vorgenommen werden, um keine Abhängigkeiten zu anderen Services zu haben. 


### Quelle
https://www.archi-lab.io/x/AgJa


