## Integration von Microservices
Die Microservices innerhalb eines Systems müssen integriert werden und miteinander kommunizieren können. Die Integration kann dabei auf drei Ebenen stattfinden:

### 1. Integration auf Ebene der UI
Das im Rahmen des Projektes entworfene System soll eine grafische Benutzeroberfläche erhalten. Folglich ist eine Integration der Microservices auf Ebene der UI möglich. Wie die Integration auf Ebene der UI aussehen könnte, ist in [folgendem Kapitel](https://github.com/Archi-Lab/fae-team-1/wiki/UI-Konzept) beschrieben. 

### 2. Integration auf Ebene der Logik
Eine Integration der Services ist aber auch auf Ebene der Logik möglich. Hierzu werden in der Regel Techniken und Protokolle verwendet wie [REST](https://github.com/Archi-Lab/fae-team-1/wiki/Spezifikation-von-REST-APIs), SOAP, RCP oder [Messaging bzw. Eventing](https://github.com/Archi-Lab/fae-team-1/wiki/Events) verwendet.

### 3. Integration auf Ebene der Datenbank
Die dritte Option stellt die Integration der Microservices auf Ebene der Daten dar. Hierzu werden in der Regel direkte Datenreplikationen zwischen den Datenbanken der Microservices bzw. Self Contained Systems verwendet. Typische Anwendungsbeispiele für Datenreplikationen sind Reporting-Anwendungen oder Data-Warehouse-Systeme.

Ein gemeinsames Datenbankschema, welches sich zwei oder mehr Microservices teilen, wäre technisch möglich, würde aber ein Verstoß gegen die Paradigmen der Microservice-Architektur darstellen. Hierbei wären die Microservices zu eng aneinander gekoppelt, da sie eine gemeinsame interne Datenrepräsentation hätten.



![image](https://user-images.githubusercontent.com/44501091/53092107-25b8d900-3514-11e9-9b67-b66b67ed96df.png) 