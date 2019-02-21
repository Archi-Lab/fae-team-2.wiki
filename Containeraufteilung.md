# Container 
![Container_v1](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/Container_v01_edit.png)

Die einzelnen Services des Bounded Context wurden auf separate Container verteilt. Mit dieser Aufteilung wird die Unabhängigkeit zwischen den Microservices gefördert. Falls ein Service ausfällt können alle anderen trotzdem weiter angesprochen werden. Außerdem ist es sinnvoll die Datenbanken der Services in eigene Container auszulagern, da diese vermutlich weniger skaliert werden müssen.
[Entscheidung für die Wahl der Datenbank](https://github.com/Archi-Lab/fae-team-2/wiki/Decision-Log#0-iteration-containerisierung).