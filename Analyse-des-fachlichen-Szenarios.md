# Aufgabe
Jedes der vier Teams hat ein [fachliches Szenario](https://github.com/Archi-Lab/fae-team-1/wiki#szenario) erhalten, welches es zu analysieren gilt. Der Fokus liegt hierbei auf der Modellierung möglicher REST APIs.
### Szenario für Team 1 - Ungewöhnliche Orte draußen 
* Ein Orts-Ereignis für die DVP mit einer bestimmten ID trifft ein. 
* Das System prüft, ob die entsprechende DVP 
  * nicht innerhalb ihres Geo-Fence-Bereichs ist, wenn dieser definiert ist, 
  * sich nicht auf einer erlaubten Route befindet, wenn dieser definiert ist, 
  * sich außerhalb der Whitelist von erlaubten Orten befindet, wenn diese definiert ist, 
  * sich auf einem Ort einer Blacklist befindet, wenn dieser definiert ist,
* Wenn eine dieser Bedingungen erfüllt ist, löst das System ein Ereignis „Ungewöhnlicher Ort“ aus. 

# Vorgehensweise
* Aufgabenstellung wird zunächst von jedem einzelnen durchlesen 
* Anschließend gemeinsame Besprechung der Aufgabenstellung und Fortschreitung zur Diskussion 

# Diskussion
## 1. Vorgang: Ein Orts-Ereignis für die DVP mit einer bestimmten ID trifft ein.
* Der DDD-Service **Ortung** meldet entweder regelmäßig den Standort der DVP oder informiert über Standortänderungen.
* Die Kommunikation zwischen dem DDD-Service **Ortung** und den beiden Microservices **Historische Location** und **Route/Ort** erfolgt nicht über eine REST-Schnittstelle.  
* Der DDD-Service **Ortung** fungiert als Message Broker und verschickt Orts-Ereignisse (Events) als Broadcast an alle Microservices.  
* Der DDD-Service **Ortung** liegt dabei nicht in der Subdomäne Ungewöhnliche Route draußen.

## 2. Vorgang: Das System prüft, ob die entsprechende DVP:
* Nach Rücksprache mit dem PO ist die Entscheidung getroffen worden, dass auf die Implementierung einer Blacklist verzichtet wird. Im übertragenen Sinne beginnt jede DVP mit einer "schwarzen" Karte, die nur einen "weißen" Bereich enthält dem Altenheim.
* Folglich sind Lokationen (seien es Routen, Orte oder GPS-Lokationen) entweder whitelisted, also explizit erlaubt oder sie sind implizit verboten. Sinngemäß gibt es also nur schwarze oder weiße Bereiche. Es gibt also keinen Graubereich, wie zuvor angenommen.
* Wenn der weiße Bereich für einen noch nicht definierten Zeitraum verlassen wird, dann wird ein entsprechendes Ereignis ausgelöst (siehe Punkt 3).

### 2.1 nicht innerhalb ihres Geo-Fence-Bereichs ist, wenn dieser definiert ist
* Entsprechend unserer Modellierung wird ein Ort durch einen Geofence und dieser wiederum durch mehrere Locations repräsentiert. Folglich ist dieser Vorgang überflüssig und wird unter 2.3 mitbehandelt.

### 2.2 sich nicht auf einer erlaubten Route befindet, wenn diese definiert ist
* Im Modell werden Routen durch eine Aneinanderreihung von Locations dargestellt.
* Fachlich betrachtet dienen Routen dazu, Orte miteinander zu verbinden. Folglich können auch mehre unterschiedliche Routen zwei Orte miteinander verbinden.
* Hierbei muss auch die ungefähre Abweichung von durchschnittlich 8 Metern berücksichtigt werden. Demnach handelt es sich bei Routen bildlich betrachtet eher um Schläuche als um Linien. 
* Wenn eine DVP eine Route (inklusive der noch zu definierenden Toleranz) für einen definierten Zeitraum verlässt, dann wird ebenfalls ein entsprechendes Ereignis ausgelöst (siehe 3.).

### 2.3 sich außerhalb der Whitelist von erlaubten Orten befindet, wenn diese definiert ist 
* Wie unter 2. beschrieben, sind alle Orte die sich nicht auf der Whitelist befinden, automatisch für die DVPs verboten. 
* Wenn eine DVP dennoch den Geofence, der einen Ort repräsentiert, für einen definierten Zeitraum verlässt, dann wird ein entsprechendes Ereignis ausgelöst (siehe 3.).
* Hierbei muss jedoch die ungefähre Abweichung von durchschnittlich 8 Metern berücksichtigt werden.

### 2.4 sich auf einem Ort einer Blacklist befindet, wenn dieser definiert ist
* Wie unter 2. beschrieben, wird auf die Implementierung einer Blacklist verzichtet. Folglich ist dieser Vorgang ebenfalls überflüssig, da er unter 2.3 mitbehandelt wird.

## 3. Vorgang: Wenn eine dieser Bedingungen erfüllt ist, löst das System ein Ereignis „Ungewöhnlicher Ort“ aus.
* Wenn eines der in 2.1 bis 2.4 beschriebenen Ereignisse eintritt, dann wird das Event Ungewöhnlicher Ort als Broadcast versendet.
* Hierfür ist der DDD-Service **Überwachung** innerhalb des Microservices **Route/Ort** verantwortlich, welcher die aktuelle (letzte) Position der DVP mit den Whitelist-Einträgen abgleicht.
* Der DDD-Service **Überwachung** fungiert dabei auch als Message Broker und empfängt die Orts-Events des DDD-Service **Ortung**, welche die aktuellen Standortdaten der DVP übermitteln.
* Gleichzeitig versendet der DDD-Service **Überwachung** die Events Ungewöhnlicher Ort.  

# Sonstige Entscheidungen
* Zur Vereinfachung des Sachverhaltes hat der PO entschieden, dass wenn das GPS-Signal bzw. die Position verloren geht, keine systemseitige Reaktion erfolgt. Dies wäre beispielsweise bei einem Ausfall der GPS-Schuhsohle oder wenn die DVP ein Gebäude betreten würde der Fall.
* Die Orts-Events also die Messages sollen durch einen Message Broker innerhalb der beiden Microservices **Historische Location** und **Route/Ort** auf vergleichbare weise interpretiert werden können. 

* Frage: Wenn die DVP den erlaubten Bereich verlässt, dann muss der DDD-Service **Überwachung** innerhalb des Microservices **Route/Ort** entscheiden, ob er das Event Ungewöhnlicher Ort verschicken muss oder nicht. Da dieses Event jedoch nicht sofort verschickt werden soll, sondern erst wenn sich die DVP für einen definierten Zeitraum außerhalb des erlaubte Geofence aufhält, muss innerhalb des Microservices **Route/Ort** gespeichert werden, wann die DVP den erlaubten Geofence zum ersten Mal verlassen hat.
 
**1. Lösungsalternative:**
* Den Microservices **Historische Location** fragen, wann die DVP zum ersten Mal den erlaubten Geofence verlassen hat.
* **Problematik:** Der Microservices **Historische Location** historisiert die Events des DDD-Services **Ortung**. Dieser persistiert jedoch nicht, ob die übermittelten Positionsdaten außerhalb des erlaubten Geofence liegen. Diese Logik ist nur im Microservices **Route/Ort** vorgesehen.  

**2. Lösungsalternative:**
* Der Microservices **Route/Ort** legt ab dem Zeitpunkt des erstmaligen Verlassens des erlaubten Geofence seine eigene Historie an. Dies wäre möglich, da beide Microservices die Orts-Events interpretieren können.
* **Problematik:** Die so angelegte Historie wäre redundant zu der im Microservice **Historische Location**.     

**3. Lösungsalternative:**
* Der Microservices **Route/Ort** persistiert ausschließlich den Zeitpunkt des erstmaligen Verlassens erlaubten Geofence.
* **Hierbei handelt es sich um die favorisierte Lösung!**

# Feedback

* Im Plenum wurde entschieden, dass der DDD-Service **Überwachung** in **Notlagenerkennung** umbenannt werden soll.
* Der DDD-Service **Ortung** liegt nicht in unserer Sub-Domäne, sondern in der Sub-Domäne **Ortung-Draußen**
* Der Mikro-Service **Lokation Historie** muss keine gesonderten Anfragen für die Domäne **Ungewöhnliches Verhalten** bereitstellen, wie z.B.: Welche DVP waren im Zeitraum Z an Position P im gewissen Umkreis U?