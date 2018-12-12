**Aufgabe für Fr, 30.11.18**
### Aufgabe

Events sammeln, die in unserer Subdomäne auftreten können bzw. welche wir von anderen Subdomänen konsumieren/benötigen. 

## Events die von unsere Microservices veröffentlicht werden:
Innerhalb der Sub-Domäne **Ungewöhnliche Route draußen** werden primär zwei Events erzeugt und veröffentlicht. Die beiden Events sind von den fachlichen Szenarios abgegleitet, die in dem [verlinkten Kapitel](https://github.com/Archi-Lab/fae-team-1/wiki/Analyse-des-fachlichen-Szenarios) erläutert sind.

### Orts Event
* Das **Orts Event** wird von dem Service **Ortung** innerhalb des gemockten Microservices **Draußen-Ortung** erzeugt. Streng genommen, handelt es sich bei diesem Event also nicht um eins, welches von unserem Microservice veröffentlicht wird.
* Wie der fachlichen Vorgabe vom PO zu entnehmen ist, werden mit Hilfe des **Orts Event** die aktuellen Standortdaten der DVP übermittelt.
* Das **Orts Event** wird von beiden Microservices innerhalb der Sub-Domäne **Ungewöhnliche Route draußen** abonniert. 
* Innerhalb des Microservice **Standortverlauf** werden die - durch das **Orts Event** übermittelten - aktuellen Standortdaten der DVP historisiert.  
* Innerhalb des Microservice **Ungewöhnlicher Aufenthaltsort** werden die Standortdaten der DVP durch den den Service **Ungewöhnliche Aufenthaltsorte erkennen** überprüft (siehe: Ungewöhnlicher Aufenthaltsort erkannt).

<img width="645" alt="orts event" src="https://user-images.githubusercontent.com/44501091/49699453-a2087500-fbd1-11e8-91fb-a9a3ac42b276.png">

**Abbildung: Orts Event**

### Ungewöhnlicher Aufenthaltsort erkannt
* Das **Ungewöhnlicher Aufenthaltsort erkannt Event** wird von dem Service **Ungewöhnliche Aufenthaltsorte erkennen** innerhalb des Microservice **Ungewöhnlicher Aufenthaltsort** erzeugt.

<img width="643" alt="ungewohnlicher aufenthaltsort erkannt" src="https://user-images.githubusercontent.com/44501091/49699462-d5e39a80-fbd1-11e8-8280-8a01271f7f67.png">

**Abbildung: Ungewöhnlicher Aufenthaltsort erkannt**

### Gewöhnlicher Aufenthaltsort erkannt
...

## Events die unsere Microservices von anderen benötigen:
...