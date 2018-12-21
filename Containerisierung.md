**Aufgabe für Fr, 07.12.18**

Aufbauend auf den Inhalt des Vortrags von Axel Burghof soll unser Code auf Container
umgestellt werden und es soll Docker Combos zur Orchestrierung genutzt werden. 

## Übersicht Container

Für jeden der beiden Microservices innerhalb der Subdomäne **Ungewöhnliche Route draußen** wurde ein Container angelegt. Darüber hinaus muss für jeden Microservice auch eine Datenbank betrieben werden. Welches konkrete Datenbankprodukt aus dem Docker Hub zum Einsatz kommen soll, steht zu diesem Zeitpunkt noch nicht fest. 

Durch den Einsatz von Containertechnik können die Microservices **Ungewöhnlicher Aufenthaltsort** und **Standortverlauf** abhängig von der Belastung, beliebig viele Container-Instanzen erstellen und somit skalieren. Da die Datenbanken jeweils in eigenen Containern untergebracht sind, können die Microservic-Container (JARs) weitestgehend unabhängig von den Datenbank-Containern skalieren. Das hat den Vorteil, dass nicht für jede Instanz eines Microservic-Containers auch ein Instanz eines Datenbank-Containers angelegt werden muss.   

![image](https://user-images.githubusercontent.com/44501091/49889413-b81c6c80-fe41-11e8-924f-64dffc696bbc.png)
**Abbildung: Übersicht Container**