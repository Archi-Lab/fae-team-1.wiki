![gastvortrag_2019_02_01_reallife_thoughtworks_schlegel_2019_01_23](https://user-images.githubusercontent.com/44501091/53302549-76576b80-385f-11e9-88c7-b2683322012a.png)

---

## How big is a Microservice?
* In einem Microservice sollten nur so viele Features implementiert werden, dass dieser vom zuständigen Team in ca. 2 Wochen neue entwickelt werden kann.
* Wenn Microservices zu groß geschnitten werden, dann führt dies dazu, dass ein System bestehend aus kleinen Monolithen implementiert wird. Dies führt in der Regel zu einer hohen Kopplung, was eine verbreitete Schwäche von monolithischen-Systemen ist. Dies mündet vielfältig in einem erhöhten Aufwand für Anpassungen.
* Microservices sind auch dann zu groß, wenn diese von einem Team nicht mehr unabhängig weiterentwickelt werden können.
* Zu kleine Microservices führen aber ebenfalls zu Problemen. So steigt der generelle organisatorische Aufwand mit zunehmender Anzahl an Microservices. Des Weiteren steigt der Infrastrukturbedarf und die Netzwerkkommunikation nimmt stark zu.
* Bei der Aufteilung der Domäne in Microservices sollte folgende Faustregel stets beachtet werden: **Always follow the Domain!** 

## Pull over push
* Die Kommunikation zwischen zwei Microservices kann Push oder Pull basierend realisiert werden. Von der Wahl des Kommunikationsparadigmas hängt ab, in welcher Richtung die Abhängigkeiten verlaufen.
* Pull sollte bevorzugt verwendet werden, da ein System, das nach diesem Kommunikationsparadigma realisiert ist, besser mit dem Ausfall eines Microservices umgehen kann. Für Microservice B ist es einfach festzustellen, welches Event als letztes konsumiert wurde. Bei der Umsetzung eines Push Kommunikationsparadigmas müsste sich Microservice A im Falle eines Ausfalls von Microservice B merken, welches Event B als letztes erfolgreich konsumiert hat. Dies ist im Vergleich deutlich komplexer.

![image](https://user-images.githubusercontent.com/44501091/53303042-01d3fb00-3866-11e9-8d5c-ed3527bf2f1a.png)

**Abbildung: Pull over push**

## No big bang releases
* Ein großer Vorteil von Microservices ist es, dass die Release-Zyklen im Vergleich zu Monolithen erheblich reduziert werden können.
* Diesen Vorteil gilt es nutzen. So sollten regelmäßig kleinere incrementielle Releases eingespielt werden. Dieser Prozess sollte im besten Fall automatisiert ablaufen.
* In jedem Fall sollten „Big-Bang“ Releases vermieden werden.

## Choreography over Orchestration
* Choreographieren stellt den "natürlichen" Weg dar, Microservices zu steuern. 
* Das Choreographieren von Microservices hat den Vorteil, dass hierdurch die einzelnen Microservices unabhängig und lose gekoppelt sind.
* Darüber hinaus ist das Verfahren besonders gut für asynchrone Kommunikationsverfahren wie Eventing geeignet.
* Nachteilig ist jedoch, dass bei solchen Systemen Testing und Debugging aufwändig ist.
* Im Gegensatz zur Orchestrierung gibt es keine zentrale Einheit, welche das Microservice-System steuert (SOA).

## Consumer driven contracts
* Consumer driven contracts stellen ein wirkungsvolles Mittel dar, um die Schnittstellen innerhalb einer Microservice-Architektur zu testen.
* Hierbei handelt es sich um high level Integration Tests, mit denen die Auswirkungen der Änderungen einer API auf die anderen Microservices innerhalb eines Systems überprüft werden können.
* Anders als bei klassischen Tests erstellt das Team, welches den abhänigen Microservice entwickelt (B), Tests für den Microservice, von dem der eigenen Service abhängig ist (B).
* Diese Tests sollten Bestandteil der Continuous delivery pipeline sein.

![image](https://user-images.githubusercontent.com/44501091/53303507-444c0680-386b-11e9-94fe-f373f0829f2b.png)

**Abbildung: Consumer Driven Contracts**

## Quelle 
https://www.archi-lab.io/x/LwNa
             