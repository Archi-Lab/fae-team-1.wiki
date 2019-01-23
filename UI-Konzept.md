**Aufgabe für Fr, 11.01.19**

### Aufgabe 

Einen groben Entwurfs des UIs (oder der UI-Bestandteile) für unsere Subdomäne erarbeiten.

---
Grundsätzlich müsste zunächst die Frage der Herangehensweise geklärt werden, SPA, Orchestrierung etc.
Aus dieser Entscheidung geht hervor ob andere Domänenübergreifenden Absprachen wie verwendete Frameworks (Angular, React, Vue, etc.).

In unserer Domäne ist vor allem eine Lösung für den Umgang mit Kartenmaterial im Kontext des UI besonders relevant. Da eine Eigenentwicklung wenig Sinnvoll erscheint, sollte eine bestehende Technologie ausgewält werden. Zwei identifizierte Möglichkeiten wären zunächst:
* OpenStreetMap ([https://wiki.openstreetmap.org/wiki/Develop](https://wiki.openstreetmap.org/wiki/Develop))
* Google Maps ([https://cloud.google.com/maps-platform/](https://cloud.google.com/maps-platform/))

Die Technologien sollten einer genaueren Betrachtung unterzogen werden um zu einer fundierten Entscheidung kommen zu können. Auch sollte die Konversation mit anderen Sub-Teams gesucht werden, falls Karten auch in anderen Domänen benötigt werden.
---
Wir würden den Microfrontend-Ansatz, da wir UI-Elemente bereitstellen, die andere Subdomänen in Ihrem jeweiligen Kontext nutzen können. Ein Beispiel hierfür wäre die Aktuelle Position der DVP, diese Funktionalität könnte in der Notlage eingebunden werden. Das Anzeigen der aktuellen Position ist auch nur Verfügbar, falls eine DVP nicht im definierten Bereich sich aufhält.

### Aktuelle Position
![aktuelle position](https://user-images.githubusercontent.com/44505674/51603475-3290df80-1f0a-11e9-9d52-fad90132ec2a.PNG)

### Gebietsverwaltung

Der Bereich, der definiert wurde, in diesem Bereich darf sich die DVP befinden und außerhalb des definierten Bereiches darf sich die DVP nicht befinden. 

Bei dem Button unten rechts, kann folgende Aktion durchgeführt werden: 
* Gebiet/Route hinzufügen 
Hierbei wird zuerst das Gebiet angezeigt, weil wir der Meinung sind, dass man eher ein Gebiet anlegt als eine Route. Deswegen der Button zur Route an zweiter „Position“. 

Wenn man in der Fläche, die umkreist ist diese kurz drückt oder wenn man auf die Route kurz drückt bzw. diese kurz gedrückt hält, dann kann folgendes durchgeführt werden: 
* Gebiet/Route bearbeiten oder
* Gebiet/Route löschen 
--> diese Button erscheinen danach, wenn man auf Fläche/Route zur drauf klickt 
