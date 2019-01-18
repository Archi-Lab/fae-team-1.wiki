### Aufgabe für Fr. 18.01.2019

Da es sich um einen Leitfaden zur Brownfield-Migration handelt, ist der Ansatz für Ihr Projekt nicht unmittelbar anwendbar. Daher reduzieren wir die Aufgabe „Extrahieren, was für Ihre Anwendung von Belang ist“ auf die Beantwortung der folgenden Fragen:

1. Herr Nockemann hat ein Zielbild eines „gut strukturierten Monolithen“ beschrieben. Wenn wir Ihnen den MS-Architekturstil nicht vorgegeben hätten, was wäre dann Ihre Wahl für Ihre Subdomäne gewesen? Gut strukturierter Monolith oder Zusammenspiel mehrerer Microservices?
a. Begründen Sie Ihre Wahl, indem Sie die Kriterien, die insbesondere in der Schlussdiskussion genannt wurden, auf Ihre Subdomäne anwenden.

Im aktuellen Projektzustand ist es nicht notwenig eine Entscheidung zu treffen, da in der behandelten Subdomäne momentan nur ein MS existiert. Dieser ist auch als ein strukturierter Monolith darstellbar. Sollte die Subdomäne "wachsen" würde an diesem Punkt erneut entschieden werden, welche Struktur besser geeignet ist. 

2. Ist dies eine Frage strategischer oder taktischer Architektur? D.h. ist eine übergreifende Entscheidung für die gesamte Applikationsdomäne (strategisch) nötig, oder kann jede Subdomäne ihre Entscheidung unabhängig für sich selbst treffen (taktisch)?


Die Clientarchitektur Auswahl ist in jedem Fall eine strategische Entscheidung. Im folgenden wird dies für die verschiedenen Clientarchitekturen erläutert. 

- Big UI: Eine UI für alle Teams
- Little frontends: Einige Teams teilen sich eine UI 
- Decomposed UI/Shared UI: Eine gemeinsame Clienttechnologie 


Die Serverarchitektur kann in den jeweiligen Subdomänen einzeln entschieden, deswegen ist hier nur eine taktische Architekturwahl notwenig. 

Somit ist davon auszugehen, dass in der Systemlandschaft beide Architekturen (MS-Architektur, gut strukturierter Monolith) enthalten sind. Bei den gut strukturierten Monolithen muss verstärkt berücksichtigt werden, dass die Unabhängigkeit der anderen MS weiterhin gewährleisten ist und somit keine Abhängigkeiten produziert werden. 


 