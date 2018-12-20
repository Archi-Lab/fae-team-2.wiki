## Probleme rest-only Architekturen:
Wiederstandsfähigkeit gegenüber einzelnen Service-Ausfällen gering (Lack of Resilience) 
Performanzverlust durch Antwortzeiten

## Grundlegendes
* Ziel des Eventings: 
providing services with data asynchron und performant
* Ein Event betrifft genau: 
1 domain entity
1 state change

Event-Technik: ID, Key (which entitiy is affected), Version, Time (when did it occur), Type (Kind of action that happened), Payload (Details) -> entire entities, not deltas

Regeln:
Events müssen selfcontained sein (nicht mit einem nachgezogenen Rest-Aufruf)
Transaktionale Vollständigkeit: man darf kein Folge-Event benötigen, um wieder in einen konsistenten Systemzustand zu gelangen
Only true facts must be published / committed (z.b. ERST in DB speichern, dann Event über Datenpersistierung abschicken nicht anders rum.)

Gründe nicht auf EVENTS zurückgreifen:
Write operations: Events können nur GET-Operations ersetzen
Clientkommunikation benötigt HTTP/REST
Zeitkritischer Datenfluss: Hier kann eventual consistency problematisch sein, d.h. REST ggf. sinnvoller

Implementierung: Kafka

4 Kafka-APIs: 
producer
Nur EIN Context produziert ein Topic
alle producer müssen events reproduzieren könnten, z.b. wenn kafka gestorben ist und wieder gestartet wurde
Eigentliche Herausforderung: So implementieren, dass wirklich keinerlei Nachrichten verloren gehen
consumer
Nachichten idem-potent verarbeiten (wenn also ein Event 2 mal ankommt, muss nach dem 2. event die Applikation im gleichen Zustand sein wie nach dem 1. )
blue/green deployments: 
Consumer wird nur nach einem succesfull processing des events verantwortlich dieses zu committen
Error Repository anstatt error log, so dass fehlermeldungen gut retrievet werden können. 
stream
connect
kapselt kafka teil weg und ist mehr in der interaktion wie mit datenbanken

Zookeper: Manager von Kafka
Kafka-Cluster

Logging: Nur die most recent version eines events 

In den REST-APIS: immer vollständig, es gibt immer GET-Schnittstellen um Daten abzuholen, auch wenn man sich ggf. an manchdne Stellen lieber auf Events verlässt. REST muss als Fallback vorhanden sein.
Consumer driven: Consumer entscheidet dann selbst ob er Informationen als Event oder REST abholen möchte

git.io/vA2MY Kafka-Repo
