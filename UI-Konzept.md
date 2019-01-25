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
Wir würden den Microfrontend-Ansatz wählen, da wir UI-Elemente bereitstellen, die andere Subdomänen in Ihrem jeweiligen Kontext nutzen können. Ein Beispiel hierfür wäre die Aktuelle Position der DVP, diese Funktionalität könnte in der Notlage eingebunden werden. Das Anzeigen der aktuellen Position ist auch nur Verfügbar, falls eine DVP nicht im definierten Bereich sich aufhält.

### Aktuelle Position
![aktuelle position](https://user-images.githubusercontent.com/44505674/51603475-3290df80-1f0a-11e9-9d52-fad90132ec2a.PNG)

### Gebietsverwaltung

### Kein definierter Bereich
![gebietsverwaltung-leer](https://user-images.githubusercontent.com/44505674/51617044-a7284600-1f2b-11e9-9f4d-84ce4c21c9a7.png)

Über den Plus-Button unten rechts, kann der Benutzer neue Routen und Gebiete definieren/anlegen.

---

### Routen und Gebiete hinzufügen
![ui-gebietsverwaltung-hinzufugen](https://user-images.githubusercontent.com/44505674/51617229-19008f80-1f2c-11e9-99b1-5e4314623674.png)

Nach dem Drücken des Plus-Buttons, kann man folgendes Hinzufügen: 
* Gebiet
* Route 

Hierbei wird zuerst das Gebiet angezeigt, weil wir der Meinung sind, dass man eher ein Gebiet  als eine Route anlegt. Deswegen wird der Button "Route" an zweiter "Position" angezeigt. 

### Definierter Bereich und definierte Route
![gebietsverwaltung-gebiete routen](https://user-images.githubusercontent.com/44505674/51617372-6250df00-1f2c-11e9-9771-e3455b47d93f.png)

Nachdem man Gebiete und Routen hinzugefügt hat, werden diese auf der Karte angezeigt. Das grün dargestellte Gebiet, sowie die gepunktete Route sind Bereiche, wo drin sich die DVP aufhalten bzw. befinden darf, ohne dass ein Event vom Typ "ungewöhnlicher Aufenthaltsort erkannt" veröffentlicht wird.   

### Bearbeiten und löschen von Gebieten/Routen
![gebiet-bearbeiten-loschen](https://user-images.githubusercontent.com/44505674/51617411-77c60900-1f2c-11e9-9806-c0b8b49d745f.png)

Wenn man eine der umkreisten Flächen oder eine Route für eine längere Zeit gedrückt hält, dann erscheinen an der gedrückten Position die Button zur Bearbeitung und Löschung des gedrückten Elementes. 
![route-bearbeiten-loschen](https://user-images.githubusercontent.com/44505674/51617434-83b1cb00-1f2c-11e9-8454-bda4a8f96ce8.png)
