# Challenges in the Field of Dynamic UI Composition for Microservices

## Was ist DUC (Dynamic UI Composition)?
DUC ist eine Möglichkeit um HTML-Seiten dynamisch zur Laufzeit zusammen zu bauen und verschiedene Fragmente per HTML-include-Tag einzubinden. Dadurch sind die Teams der einzelnen Microservices sogar im Frontend von einander Unabhängig und können dennoch Fragmente der anderen benutzen. Der Kunde selbst merkt von dieser Zusammensetzung nichts.
![rewe digital_duc](https://user-images.githubusercontent.com/44505674/52113440-981b5500-2609-11e9-9a0a-501494d19616.jpg)

## Challenges

### Simplicity & Maintainability
* HTML Standards und Konzepte verwenden, z.B. der genannte include-Tag
### Routes
* Parameter müssen aufgelöst werden
* Es werden nur Absolute Pfade verwendet, um Missverständnisse zu vermeiden
* Dynamisches Routing für Testgruppen ist möglich
### Asset handling
* CSS und JS müssen mit einem Scope/Präfix versehen werden, um ungewünschte Vermischung bei den Assets zu vermeiden
* In HTTP2 ist es ohne dieses Extra möglich
### Performance
* TTFB (Time to first Byte) ist wichtigste Metric

## Vorteile
* 100% Entkoppelte Teams im Sinne der Frontends, dadurch können mehr Mitarbeiter an der UI parallel arbeiten
* Einmalig Zentrale Entwicklung von Logging, Session, Security
* Testen von UI für eine kleine Testgruppen, um Ergebnisse zu vergleichen
* Schnelles Deployment