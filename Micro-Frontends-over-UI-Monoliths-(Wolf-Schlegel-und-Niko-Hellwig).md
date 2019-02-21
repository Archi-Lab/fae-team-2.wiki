_**TODO:**_
* _**Nochmal inhaltlich reviewen**_
* _**Kann man die eingebundenen Grafiken ggf. rausnehmen?**_
* _**Kann man die Tradeoffs irgendwo schön noch erklären? (wie wichtig ist UX in dem projekt vs Skalierbarkeit und damit zusammenhängende Architekturkonsequenzen, etc. )**_
* _**Kommunikationsmethoden sollten etwas mehr "fleshed out" sein. Die Stichpunkte da erklären noch nicht genug.**_

## Wieso Micro Frontends?
Gleiche Gründe wie bei der Entscheidung für Microservice gegenüber Monolithen:
* Teamgröße
* Skalierbarkeit
* Wartbarkeit
* Unabhängigkeit bei Deployments

## _Headful_ Microservice

<img src="https://github.com/Archi-Lab/fae-team-2/wiki/ressources/headfull_ms.png" alt="headful microservices"  width="35%">

Der Klärungsbedarf sinkt gegenüber einer _headless_ Lösung, wo ein einzelnes UI Team Inhalte abstimmen und umsetzen muss. Dieses Team kann sich als Flaschenhals entpuppen.
Die Schlussfolgerung weniger eng gekoppelte Teams bedeuten weniger Abhängigkeiten gilt also auch für UI!

Bezüglich Technologieabhängigkeit zwischen den Teams, muss Folgendes bedacht werden: Ein gemeinsames UI setzt zumindest auf dem Basislevel eine gemeinsame Technologiewahl voraus.

Es stellt sich bei UI die Frage:** User experience** vs **time to market**?

## API vs BFF (_Backends for Frontends_)
Die Service API bildet die Fachlichkeit ab, also unsere Domäne und ist in dem Sinne das stabilste was man hat. Bildet man die nicht richtig ab, findet man neue fachliche Konzepte, was sehr wichtig ist!
Eine ähnliche Aussage wie die von Herrn Drotbohm: Man möchte keine Backend-Applikation für eine bestimmte Form des Frontends schreiben.

Es gibt drei allgemein akzeptierte Methoden zur Kommunikation zwischen Frontend und Backend MS:
* Frontends to Backends
   * Mehr Datenverkehr, da Internet verwendet wird 
* Backend direct
   * Weniger Datenverkehr
   * Asynchron
* Backends for Frontends Schicht
   * BFF dürfen keine Business Logik beinhalten --> Dienen nur der Zusammenführung von Komponenten

<img src="https://github.com/Archi-Lab/fae-team-2/wiki/ressources/ui_backend_bff.png" alt="bff"  width="70%">

## Wiederverwendbare Komponenten
* Decomposed UI
   * Besteht aus Bestandteilen aus allen Microservices
* Shared UI
   * Teams können eigene UI Komponenten entwerfen, die in einem UI an unterschiedlichen Stellen eingesetzt werden können (Beispiel Widgets)
* Re-use versus Decomposition
   * Je fachspezifischer eine Komponente wird, desto schwieriger wird eine Wiederverwendbarkeit
   * Nicht komplizierter machen, als es nötig ist.
   * Entscheidungshilfen für, oder gegen Wiederverwendbarkeit: 
        * Der selbe Bounded Context? Ja, dann Re-use
        * Die selben Users and Needs? Ja, dann Re-use
        * Kosten der Kopplung? Abwägen wie viel technische Abhängigkeit noch gut für das Unternehmen ist?
   * Reuse versichert Konsistenz (mit dem Preis der Kopplung)
   * Funktionale Dekomposition ermöglicht Autonomie

## Weitere Hinweise
   * Immer auf den Unternehmenswert achten
   * Auf die _Microservice Envy_ achten: Braucht das Unternehmen Microservices?
   * Immer der Domäne folgen