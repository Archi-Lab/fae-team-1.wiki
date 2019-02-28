<img width="200" alt="projektstruktur" src="https://user-images.githubusercontent.com/44511324/53566324-1a8d2b00-3b5c-11e9-9ccf-06a44bdd1350.png">

In der Abbildung ist die wesentliche Struktur innerhalb der Implementierung zu erkennen. Zunächst findet eine Unterteilung in **core**, **infrastructure**, **persistence** und **presentation**. Die Anordnung von diesen kann man sich wie in der Folgenden Grafik veranschaulicht vorstellen.

<img width="400" alt="architecture" src="https://user-images.githubusercontent.com/44511324/53567329-32b27980-3b5f-11e9-8b69-4d7ddfc12777.png">

Quelle: [Jason Tyler](https://www.slideshare.net/JasonTaylor171/building-enterprise-apps-with-aspnet-core-21)

Durch diese Aufspaltung der verschiedenen Verantwortlichkeiten wird es möglich, einzelne Bestandteile der Anwendung zu einem späteren Zeitpunkt einfach austauschen zu können. Innerhalb des Core befindet sich der Application und Domain Layer. Die möglichen Objekte in der Domäne wie Entities, Value Objects etc. sind hier beheimatet. Zusätzlich sind durch Interfaces Repositories und andere Services definiert die durch die äußeren Schichten implementiert werden müssen. Im Persistence Layer, werden die im Core definierten Repositories durch die Verwendung von Spring-Data und JPA implementiert. Im Infrastructure Layer ist das Messaging Backend auf der Basis von Apache Kafka umgesetzt auch dies implementiert durch den Core vorgegebene Services. Abschließend im Presentation Layer, sind die REST Controller zu finden welche die notwendigen CRUD Operationen für das anlegen und verwalten von Routen und Orten bereitstellen.

Für die notwendigen Berechnungen mit Geodaten (Erkennung ob dementiell veränderte Person sich auf einer der angelegten Routen oder Orte befindet) verwenden wir [PolyUtil](http://googlemaps.github.io/android-maps-utils/javadoc/com/google/maps/android/PolyUtil.html), eine Utility Bibliothek von Google, welche normalerweise in Android Awendungen zum einsatz kommt.