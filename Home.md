# Herzlich Willkommen zum Wiki von Team #1! 
##  „Ungewöhnliche Route draußen"

## Teammitglieder 
* Birsen
* Dennis 
* Marcel
* Peter
* Thomas

## Kurzbeschreibung der Subdomäne 
Unsere Subdomäne befasst sich mit der „ungewöhnlichen Route draußen“. 
Die Subdomäne umfasst hierbei die Verwaltung von Orten bzw. Gebieten und Routen, auf denen sich die dementiell veränderte Person aufhalten darf. Befindet sich die dementiell veränderte Person an einem für sie ungewöhnlichem oder verbotenen Aufenthaltsort, wird dies gemeldet. Zudem wird der Standortverlauf der dementiell veränderten Person historisiert und für eine spätere Analyse zur verfügung gestellt. 

![](https://fraeulein-draussen.de/wp-content/uploads/2018/07/grand-teton-nationalpark-roadtrip-e1531205268141.jpg)

**Abbildung: Draußen**
 
## Leitfragen
* Ist die DVP an einem Ort, wo sie normalerweise nicht ist? 
* Auf welchen Strecken / in welchen Gegenden ist sie normalerweise? 
* Ist sie an einem gefährlichen Ort? Welche Orte sind gefährlich für die DVP? 

## Use Cases 
* Bei ungewönlichem Aufenthaltsort der 
DVP eine Nachricht senden 
* I2_UC03 Orte/Routen/potentielle Anlaufstellen anlegen, ändern, löschen 
* I2_UC02 Besuchte Orte und potenzielle Anlaufstellen einsehen 
* I2_UC07 Bewegungsprofil anzeigen
* Aus Bewegungsprofil typische Routen 
konstruieren (als BP) 
* Whitelisting: Ungefährliche Aufenthaltsräume als Geofence festlegen (CRUD, durch die BP) 
* Blacklisting: Gefährliche Aufenthalts- räume festlegen (CRUD, durch die BP) 
* I2_UC15 Aktuellen Standort eines demenziell Veränderten verfolgen (als BP oder fachlicher Admin) 
* DVP zeigt ungewöhnliches Bewegungsmuster 

## Szenario 
* Ein Orts-Ereignis für die DVP mit einer bestimmten ID trifft ein. 
* Das System prüft, ob die entsprechende DVP 
  * nicht innerhalb ihres Geo-Fence-Bereichs ist, wenn dieser definiert ist, 
  * sich nicht auf einer erlaubten Route befindet, wenn dieser definiert ist, 
  * sich außerhalb der Whitelist von erlaubten Orten befindet, wenn diese definiert ist, 
  * sich auf einem Ort einer Blacklist befindet, wenn dieser definiert ist,
* Wenn eine dieser Bedingungen erfüllt ist, löst das System ein Ereignis „Ungewöhnlicher Ort“ aus. 

---
## Quelle
Abbildung Draußen: https://fraeulein-draussen.de/wp-content/uploads/2018/07/grand-teton-nationalpark-roadtrip-e1531205268141.jpg 