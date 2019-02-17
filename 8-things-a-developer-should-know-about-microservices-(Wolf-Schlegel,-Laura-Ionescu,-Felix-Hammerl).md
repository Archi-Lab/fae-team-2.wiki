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
