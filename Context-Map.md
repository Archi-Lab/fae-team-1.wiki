### Version 2 - Aufgabe 
Auf Grund der methodischen Kritik im ersten Anlauf, wurde das Vorgehen für den zweiten Anlauf angepasst.
[1. Anlauf](https://github.com/Archi-Lab/fae-team-1/wiki/1.-Version-Context-Map)

So soll sich die neue Context Map auf die folgenden Building Blocks beschenken und die Beziehung zwischen diesen soll unidirektional dargestellt werden: 
* Entity
* Value Object
* Aggregate
* Aggregate Root

### Version 2 - Vorgehensweise
Die im ersten Anlauf erstellte Context Map wird als Grundlage verwendet und in ihrer Komplexität reduziert. Hierfür wird auf die Verwendung von Repositories und Services verzichtet.

Stattdessen soll der Fokus jetzt auf die Aggregates bzw. Aggregate Roots gelegt werden, die im Kern aus den im ersten Anlauf definierten Entitys und Value Objects bestehen. 

Im Zuge dessen wurden die Repositorys **Orte**, **Routen** und **Location Historie** zu den Aggregate Roots **Ort**, **Route** und **Historische Location**.     

### Diskussion
Was genau ist ein Aggregate?
* Bei einem Aggregate handelt es sich um eine Zusammenfassung von Objekten (Entitys und Value Objects), die einer starken Bindung unterliegen und somit zusammengehören.  
* So kann man nicht ein Element eines Aggregates ändern, ohne die anderen Elemente zu betrachten. Hierbei handelt es sich in der Regel um Fachobjekte, die eng miteinander verbunden sind (z.B.: **Ort** und **Geofence**).
* Jedes Aggregate hat ein Aggregate Root, welches den Zugriff auf die Elemente des Aggregates durch andere Elemente außerhalb des Aggregates ermöglicht. Das Aggregate Root definiert hierfür Konsistenzregeln, die eingehalten werden müssen.
* Bei der späteren Implementierung des Modells soll jedes Aggregate als eigenständiges Java-Projekt umgesetzt werden.     

Soll auch die Entity **Bezugsperson** in unsere Context Map aufgenommen werden?
* Primär gehört die **Bezugsperson** in die Subdomäne **Dementiell veränderte Person**. 
* In der Subdomäne **Ungewöhnliche Route draußen** wird von der **Bezugsperson** eigentlich nur der Identifier, also eine ID benötigt.
* Da dies jedoch für die Implementierung einer Zugriffsberechtigung notwendig ist, hat sich die Gruppe dazu entschlossen, die **Bezugsperson** in die Context Map aufzunehmen. Fachlich betrachtet, darf nur eine der **DVP** zugeordnete **Bezugsperson** **Orte**, **Routen** und **Locations** anlegen, löschen und bearbeiten.  

Muss die **DVP** und die **Bezugsperson** innerhalb der Aggregates aufgeführt werden oder sollen diese außerhalb der Aggregates, vielleicht auch außerhalb des Bounded Contexts, auf das Aggregate Root zugreifen?    
* Vorteil: Wenn die beiden Elemente in das Aggregate aufgenommen werden, dann müssen später die anderen Microservices nicht wegen den Daten der **Bezugsperson** angesprochen werden.
* Nachteil: Es entstehen redundante Datensätze, die dann in den einzelnen Microservices redundant oder ggf. inkonsistent vorliegen. Dies ließe sich durch eine zentrale Datenhaltung innerhalb eines Microservices verhindern. 
* Entscheidung: 
Da eine zentralisierte Datenhaltung im Kontext einer Microservice Architektur nicht zwangsläufig erforderlich ist und es der Gruppe wichtig ist, möglichst unabhängig von den anderen Subdomänen agieren zu können, wurde die Entscheidung getroffenn, die **DVP** und die **Bezugsperson** in die Aggregates mit aufzunehmen.  

Muss in das Aggregate **Historische Location** der **Zeitpunkt** als Value Object mit aufgenommen werden?
* Für die bereits in Version eins erläuterten statistischen Operationen, ist der **Zeitpunkt** wann eine **DVP** eine **Location** besucht hat von großer Bedeutung. Folglich konnte sich die Gruppe darauf einigen, den **Zeitpunkt** als eigenes Value Object mit in den Aggregate **historische Location** aufzunehmen. Der **Zeitpunkt** ist somit nicht mehr nur ein Attribut des Value Object **Location**. 

### Ergebnis
Die Gruppe konnte sich auf die einzelnen Fachobjekte und deren grobe Beziehung untereinander einigen. Darüber hinaus wurde festgelegt, um welche Building Blocks es sich bei den einzelnen Fachobjekten handelt. Die Zuordnung erfolgte folgendermaßen:

Aggregate Root 
* Ort
* Route
* Historische Location

Value Object 
* Kontaktdaten
* Geofence
* Location
* Zeitpunkt

Entity
* DVP
* Bezugsperson 

**Abbildung: Context Map v2**

<img width="747" alt="newcontextmap" src="https://user-images.githubusercontent.com/44501091/47955925-0dda3b00-df9f-11e8-97a9-72ed038080b8.png">

### Feedback:
Prof. Bente hat angemerkt, dass die Verwaltung von **Anlaufstellen** eigentlich nicht in der Subdomäne **Ungewöhnliche Route draußen** liegt. Hierbei handelt es sich um einen Fehler bzw. eine unklar definierte Stelle im Anforderungsdokument.

### Version 3 

Bisher hat sich die Gruppe drauf verständigt, dass **Orte** die mit **Kontaktdaten** verknüpft sind, als **Anlaufstellen** betrachtet werden. Dieser Aspekt entfällt in Zukunft aus dem oben genannten Grund von Herrn Bente.

Folglich wird das Value Objekt **Kontaktdaten** aus dem Context Map der Subdomäne **Ungewöhnliche Route draußen** entfernt.

Zudem hat sich die Gruppe dazu entschieden, den Microservice Route mit dem Microservice Orte zu verbinden. Da, sonst niemals eine Entscheidung getroffen werden kann, ob eine DVP an einem Ort ist bzw. sich auf einer Route befindet, wo diese nicht sein darf. Anhand einer Liste, ob White oder Black  soll definiert werden, wo sich die DVP befinden darf oder nicht. Dadurch würde hier eine Trennung nicht sinnvoll sein. Dabei bleibt der Microservice zur Historischen Location bestehen, da es hierbei lediglich um eine Auflistung von den Orten/Routen handelt. 

**Abbildung: Context Map v3**

![contextmap_zwei_ms](https://user-images.githubusercontent.com/44506121/49283232-872b5780-f491-11e8-8b42-6e973c3cd0a0.jpg)