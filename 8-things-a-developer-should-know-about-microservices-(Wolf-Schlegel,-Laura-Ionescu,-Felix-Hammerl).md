* Größe von Microservices
  * Wenige Wochen neu schreiben
  * Bounded Context
  * Zu große -> kleine Monolithen
  * Zu kleine MS hoher Kommunikationsaufwamd
  * Always follow the domain
* No Big Bang Releases 
  * Kleine inkrementelle Änderungen
* Pull over Push
  * Pulling: autoabarbeitung von Eventstreams
  * Push bei einzeln auftretenden Events oder manueller Fehlerbehandlung
* Choreography over Orchestratiom
  * Orchestration (starke Abhängigkeiten)
  * Choreography (lose Kopplung, asynchron)
* Microservice Templates
  * Oft benötigte Komponenten wie Logging, Monitoring und Persistence
  * Template mit benötigten Komponenten
 Use before reuse
* Security
  * Geheimnisse an zentraler Stelle verschlüsselt speichern
  * Service beim Start mit Token Geheimnis erfragen und speichern
* Componente Security
  * Externe Komponenten werden immer verendet, bringen allerdings inhärente Risiken mit sich
  * Gleiche Rechte wie eigener Code
  * Müssen auf aktuellem Stand gehalten werden
  * Automatiserte Wege um Sicherheitslücken zu erkennen und Aktualisierungen zu starten
* Consumer driven contracts
  * High level Integration Test
  * Test vom Consumer erstellt für Producer-Team

## 1. How Big is a Microservice?
Die Größe eines Microservice kann variieren, wobei sowohl zu große als auch zu kleine Microservices Nachteile mit sich bringen. Als Startpunkt um die Größe festzulegen bietet sich der Domänenschnitt und Bounded Context an. Die letzendliche Festlegung der Microservices orientiert sich daran, wie hier sinnvolle Schnitte und Aufteilungen vorgenommen werden können, die einer losen Kopplung dienlich sind. 

Eine Faustregel ist: Innerhalb weniger Wochen sollte jeder Microservice komplett neu geschrieben werden können. 

## 2. Incremential Releases
Es wird stark davon abgeraten, große, allumfassende Änderungen auf einen Schlag live gehen zu lassen. Ein solches Vorgehen wird als Big Bang Release bezeichnet. 

Empfohlen wird stattdessen auf kleinere incrementielle Releases zurückzugreifen.

## 3. Microservice Templates

Es empfiehlt sich der Gebrauch von Microservice-Templates für Monitoring, Logging und Persistence, so dass diese wiederzuverwendenden Bestandteile beim Neuanlegen eines Microservices gleich beinhaltet werden.

## 4. Component Security

Als Komponenten zählen in diesem Sinne bspw. der Kernel, Docker Images, Gradle, npm, etc.

Besonderes Augenmerk auf CVEs (common vulnerability and exposures). Dabei handelt es sich Sicherheitslücken von eingebundenen Komponenten, von denen dauerhafte Gefahr ausgeht.

Essentiell ist ein aggressives Updaten der Komponenten

Quick wins:
    1. Version der genutzten Komponenten kennen
    2. Wissen ob Komponenten angreifbar oder veraltet sind
    3. _Vulnerability-Scanning_ für Dependencies automatisieren
    4. Update-Prozesse automatisieren
    5. Kompatibilität von geupdateten/gepatchten Libraries testen
    6. Komponentenkonfiguration sichern

## 5. Pull over Push
   Services fordern exakt die Daten mittels _pull _an, die sie brauchen. Es wird nicht gezielt an andere Services _gepusht_. Dies ist insbesondere für Errorhandling vorteilhaft.

Events und Ressourcen sollten hierbei separiert werden und Protokolle sollten gegenüber Produkten priorisiert werden, um sich von letzteren nicht zu abhängig zu machen.

## 6. Choreography over Orchestration
Die als Choreographie bezeichnete Kopplung zwischen Teams und hohe Selbstbestimmung der Teams ist wünschenswert und ein zentraler Bestandteil des Konzepts _Microservice_. Daher steuert keine zentrale Orchestrierung (wie bei SOA) die Microservicelandschaft.

Es ist auch denkbar, einen Mittelweg zwischen Choreographiie

High level orchestration and bilateral choreography

## 7. Secrets Management
## 8. Consumer Driven Contacts

