<img width="745" alt="bildschirmfoto 2019-02-09 um 16 11 16" src="https://user-images.githubusercontent.com/44506121/52522410-68152700-2c85-11e9-938b-9f0c67fcbcec.png">

---

## Möglichkeiten um das Frontend zu Skalieren und sich von einem Monolithen loszulösen:

### Single Page App
Hier wird mit dem MS-backend gesprochen, der Client spricht hier nur mit einem Service (Endpunkt). Dies führt dazu, dass die Authentifizierung viel leichter ist. Dies ist jedoch keine Lösung, da man nur ein Frontend Repository hat. Mehrere Leute arbeiten in der gleichen Single Page App. Man möchte dynamisch vorgehen und nicht statisch (nicht geeignet die Single Page App., man hat nur ein Repository und es ist alles statisch und das Ziel kann nicht verfolgt werden das Frontend zu skalieren).

### Jeder MS hat ein eigenes Frontend
Es ist keine Trennung Vorhanden (z.B. ist der Warenkorb auf der Webseite an mehreren Stellen vorhanden). Hierbei entsteht das Problem der Konsistenz. 

### Lösung dazu: DUC (Dynamic UI Composition)
DUC ist eine Möglichkeit um HTML-Seiten dynamisch zur Laufzeit zusammen zu bauen und verschiedene Fragmente per HTML-include-Tag einzubinden. Dadurch sind die Teams der einzelnen Microservices sogar im Frontend von einander Unabhängig und können dennoch Fragmente der anderen benutzen. Der Kunde selbst merkt von dieser Zusammensetzung nichts.
* Ein Service hat das Grundrezept und die anderen Services können daran teilnehmen, indem sie ihre UI-Fragmente zur Verfügung stellen. 
* DUC: Der alte Monolith wird in die Microservicewelt gehievt und das Frontend wird skalierbar gemacht 
* DUC stellt eine ganze Familie von Microservices dar 
* Jedes Team arbeitet für einen Frontend-Bereich, dadurch hat jedes Team die Kontrolle über den Service, den das Team baut 



## Challenges

### Simplicity & Maintainability
* So weit wie möglich sollten HTML-Standards verwendet werden 
### Routes
* Parameter müssen aufgelöst werden
* Es werden nur Absolute Pfade verwendet, um Missverständnisse zu vermeiden
* Dynamisches Routing für Testgruppen ist möglich
### Teamplates & Includes: 
* Absolute URLs verwendet, aufgrund der Performance. Relative URLs haben bei Browsern den Nachteil, dass diese immer interpretiert werden müssen
* Jedes Fragment kommt von einem Microservice, es gibt keine Referenz auf sich selbst
* Includes werden parallel vom Parser aufgelöst

### Asset handling
* CSS und JS müssen mit einem Scope/Präfix versehen werden, um ungewünschte Vermischung bei den Assets zu vermeiden
* HTTP 2 macht die Bereitstellung von mehr als einer Asset-Datei möglich

### Migration the Monolith
* Fallback-Logik: Keine 404 werfen, wenn etwas nicht funktioniert, sondern die alte Seite wiedergeben 

### Performance
* TTFB (Time to first Byte) ist die wichtigste Metric
* Ein schneller HTML-Parser, No-Locking, Fragment-Caching, Streaming und Distributed Parsing sind hier die Schlüssel zum Erfolg
* Parsed Fragmente werden im Cache gespeichert
* Fragments dürfen nur als einzelnes aus der Kette genommen werden und abgespeichert werden (Mann kann ein statisches Fragment haben, dass wiederum dynamische includes haben kann)

## Vorteile
* 100% Entkoppelte Teams im Sinne der Frontends, dadurch können mehr Mitarbeiter an der UI parallel arbeiten
* Skalierung der Frontend-Entwicklung
* Zentrale Einheit zur Entwicklung und Anbindung von Middleware (Session, Logging, Metriken, Sicherheit, Tracking)
* Testen von UI für eine kleine Testgruppen, um Ergebnisse zu vergleichen
* Schnelles Deployment

## Quelle
https://www.archi-lab.io/x/LANa