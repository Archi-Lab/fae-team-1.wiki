## Übersicht Container

Der Ungewöhnlicher-Aufenthaltsort-Microservice wird als Docker Container bereitgestellt. Neben dem Microservice betreiben wir auch die benötigte Datenbank und zudem einen Loadbalancer als Docker Container. Die Anzahl der Instanzen des Ungewöhnlicher-Aufenthaltsort-Microservice ist hierbei variabel, während von Datenbank und Loadbalancer jeweils nur eine Instanz vorhanden ist. Die Aufgabe des Loadbalancers ist es, eingehende REST Aufrufe in Richtung der Ungewöhnlicher-Aufenthaltsort-Microservice Instanzen zu orchestrieren. 

Die Abbildung zeigt die zuvor beschriebenen Einzelheiten schematisch. Der Vollständigkeit halber, ist auch der Kafka Message Broker mit abgebildet. Zusätzlich illustrieren die Boxen um die Container, wie diese mittels Netzwerken miteinander verbunden sind.

![container](https://user-images.githubusercontent.com/44511324/53539243-112aa100-3b11-11e9-8e05-b9105b25df9d.jpg)

**Abbildung: Container**