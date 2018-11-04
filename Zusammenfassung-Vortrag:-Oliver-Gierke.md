### REST von A bis Z - Workshop
* REST Grundlagen
* Repräsentationsdesign
* REST Beyond the Obvious

<img width="679" alt="gastvortrag_oliver_gierke" src="https://user-images.githubusercontent.com/44501091/47963469-2c871300-e02d-11e8-86da-39dc14e45698.png">


* Architektonische Einschränkungen führen positive Eigenschaften herbei:
1. Weiterentwicklungsfähigkeit der Software
2. Skalierbarkeit
3. Fehlertoleranz

* Es ist nicht das Ziel Geschäftslogik in den Client zu verschieben. Vielmehr geht es darum, kleine teile der Geschäftslogik aus dem Server ebenfalls clientseitig zu implementieren.

* Je weiniger die einzelnen Systeme und Teams miteinander reden müssen, desto unabhängiger können sie sich weiterentwickeln.

* Bei der Entwicklung von Microservices ist die Weiterentwicklungsfähigkeit der APIs der Schlüssel zum Erfolg.

* Es gibt vier verschiedene API-Abstraktionsebenen
1) Presentation
2) Process Flow --> Auf dieser Ebene sind APIs nützlich und spezifisch.
3) Domain Logic --> Auf dieser Ebene können APIs einfach durch Spring Data REST bereitgestellt werden. 
                --> Diese APIs sind wiederverwendbar, aber auch unspezifisch. 
4) Data         --> Hier handelt es sich meistens um CRUD-Operationen über HTTP bzw. JDBC.

* Je generischer eine API ist, desto größer ist Kopplung.         
