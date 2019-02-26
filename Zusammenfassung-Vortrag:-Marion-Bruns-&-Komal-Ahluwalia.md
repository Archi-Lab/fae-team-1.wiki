<img width="1098" alt="bildschirmfoto 2019-02-26 um 18 43 37" src="https://user-images.githubusercontent.com/44506121/53434286-89507400-39f6-11e9-8c3c-be0e3c7fa3ae.png">

---


## Resilience

Software wird stets verändert. Dadurch entstehen unweigerlich Fehler. Auch sonst können beim Betrieb Fehler auftreten, durch Ausfälle o.ä.
Ziel ist nicht alle Fehler zu verhindern, sondern im Falle eines Fehlers möglichst schnell und richtig reagieren zu können.
Dazu müssen vorher bestimmte Voraussetzungen geschaffen werden und Prozesse festgelegt werden.

### Fehler
* Einfachste Definition: Service ist down
* Oder erreichbar, aber nur mit hoher Latenz
* Fehlerarten:
  * Netzwerkfehler
  * Ausgefallene oder überlastete Datenbank
  * Legacy Systeme ausgefallen
  * Service-to-Service Kommunikation schlägt aufgrund von Änderungen fehl
  * Festplattenausfälle
  * Fehler by design

### Maßnahmen

#### First Class Citizens
* Continous Delivery Pipeline
* Monitoring, Logging und Tracing
* Viele Test, große Abdeckung:
  * Unit Tests
  * Integration Tests
  * Consumer Driven Contract Tests
  * Functional Tests
  * Performance Test
* Kompletten Automatisierungs und Infrastrukturcode in der Quellcodeverwaltung

#### Resilience steigern
* Skalierung von Services
* Feature Toggles
* Circuit Breaker
* Isolation (Services entkoppeln)
* Caching

#### Vorbereit sein auf den Ernstfall
* Backups. Rücksicherung testen.
* Produktionsnahes Testsystem
* Automate as much as possible

## Observability

Man muss verstehen, was in einer Anwendung passiert.
Die Anwendung muss von Beginn an darauf ausgelegt sein, diese Informationen bereitzustellen.

### Arten:
* Logging
  * Errors, Events mittels der gleichen Libraries loggen
  * Namenskonventionen und Standardisierung des Formates, damit einfach durchsuchbar
  * Fehler zählen
  * Metriken auf Dashboard darstellen
  * ggf. Standardtools verwenden (ELK Stack)
* Monitoring
  * Funktioniert die Anwendung? (Health Check Endpoint)
  * Metriken für die verschiedenen Systembestandteile definieren
    * Anzahl 500er Fehler
	* Anzahl 400er Fehler
	* Seitenladezeit
	* Anzahl von domänenspezifischen Events
	* Weitere sinnvolle auf tieferen Anwendungsebenen
* APM and Tracing
  * Performance Monitoring der Anwendung
  * Tracing einer Anfrage durch das gesamte System sicherstellen. Identifier in den verschiedenen Komponenten verwenden.
* Alarmierung
  * Verschiedenste Kanäle möglich
    * Email
    * Slack
	* WebHooks
    * Telefon
    * ...
  * Sinnvolle Schwellwerte definieren. Sonst stumpfen die Beteiligten ab und ignorieren die Meldungen und somit entgehen wirklich kritische Nachrichten.
    
## Disaster Recovery Strategies

Man muss das Disaster möglichst schnell mitbekommen. Dann können entsprechende Maßnahmen getroffen werden.

* Rollback
  * One Click Rollback
  * Blue / Green Deployments
* Forward Fix
  * Zeit bis in Produktion möglichst gering
* Escalate
  * Wer muss wann worüber informiert werden. Vorher festlegen.

## Quelle 
https://www.archi-lab.io/x/8gJa