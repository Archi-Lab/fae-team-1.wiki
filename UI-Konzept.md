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