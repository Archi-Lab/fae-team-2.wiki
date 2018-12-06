# Version 1 (Aktueller Stand)
![container_v01](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/Container_v01.png)

Die einzelnen Services des Bounded Context wurden auf seperate Container verteilt. Mit dieser Aufteilung wird die unabhängigkeit zwischen den Microservices gefördert. Falls ein Service ausfällt können alle anderen trotzdem weiter angesprochen werden. Außerdem ist es sinnvoll die Datenbanken der Services in eigene Container auszulagern, da diese vermutlich schneller skaliert werden müssen.