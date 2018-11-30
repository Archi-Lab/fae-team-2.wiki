In diesem Log werden wöchentlich die Gründe für die Architekturentscheidungen, die wir getroffen haben, dokumentiert.

## 30.11.2018
### Kalender
* Problemstellung: Es soll verhindert werden, dass der gesamte Kalender mit all seinen Einträgen verschickt werden muss. Dafür haben wir zwei Lösungen in Betracht gezogen:
    * Eine Projection, die den Kalender beim Zugriff auf die DVP zugänglich macht. Dafür haben wir uns entschieden.
    * Eine eigene Entität für Kalender und Kalendereinträge einpflegen.
* Es wird ein Kalender Value Objekt erstellt, dass die Kalendereinträge verwaltet
### Klassifizierung der Subdomäne
* Entsprechend dem Vortrag Ansgar Brauners sehen wir die Subdomäne _Dementiell Veränderter_ zwischen generic und supportive domain.

## 16.11.2018
### Use Cases
* _Ereignisprotokoll einsehen_ hinzugefügt
* _Bewegungsprofil einsehen_ hinzugefügt
### Mono- vs Multirepository: 
* _Entweder_ **alle** Microservices in ein Repository (Mono, vgl. Google, Facebook) _oder_ **jeder** Microservice **einzeln** in ein eigenes Repository (Multi, vgl. Netflix)
* Domänenweise unüblich --> aktuelle Teamaufteilung nicht wirklich in der Praxis zu finden
* Wenn wir die Teams auseinander halten möchten, bleibt die Multirepository Lösung
### 1. Iteration: REST API
* Es wurden für alle Value Objects/Entities */edit und */create Ressources angelegt
* {ab-id} wurde aus dem POST request für die Fähigkeiten entfernt. Stattdessen wird via PUT die Fähigkeitenliste aktualisiert. die ab-id der betreffenden Fähigkeit wird dann im HTTP-Body mitgeschickt
* Ein Szenario (Termin für DVP anlegen) wurde als REST mit Hypermedia durchgespielt und dokumentiert
### 1. Iteration: Spring Boot Implementation
* Alle Attribute müssen explizit werden
* REST Controller
* POM um angegebene Bibliotheken erweitern
### 3. Iteration: Context Map
* Der Hauptverantwortliche wird zu einer Rolle im Aggregat der Bezugsperson
* Das Aggregat der Bezugsperson wird für die eindeutige Begrifflichkeit in "Assoziierte Instanz" umbenannt (short 'AsI')
* Es ergeben sich 2 Microservices: DVP und AsI, weil die AsI neben der Verknüpfung zur DVP auch noch Nutzerverwaltungsaufgaben für AsIs hat.
* _Positionsdaten_ wurde in _Bewegungsprofil_ umbenannt. Das ist nach unserem Verständnis konform mit der Definition des Bewegungsprofils im Lastenhefts und hat den Hintergrund, dass wir den Use Case _Bewegungsprofil einsehen_ hinzugefügt haben
* _Ereignisprotokoll/-historie_ wurde in _Ereignisprotokoll_ umbenannt. Das hat den Hintergrund, dass wir den Use Case _Ereignisprotokoll einsehen_ hinzugefügt haben
## 09.11.2018
### 0. Iteration: REST API
* Alle bisher angedachten Geschäftsprozesse wurden skizziert und als Entwurf in tabellarischer Form dokumentiert.
* Fähigkeiten sind keine Personenbezogenen Objekte (Beispiel: 'In den Bus einsteigen' sollten mehrere Personen können). Deshalb gibt es zwar die Möglichkeit die Zuordnung einer Fähigkeit herzustellen oder zu lösen, aber zur Zeit nicht, die Fähigkeit selber zu erstellen oder zu entfernen.
* Es gibt zwar die Möglichkeit beispielsweise einen Kalender aufzurufen, und Termine anzulegen, allerdings keine, den Kalender selbst anzulegen. Die DVP hat also einen Kalender bei der Erstellung anzulegen (realisiert über @ElementCollections und Listenobjekte). Das gleiche gilt für die Fähigkeitenliste, die Positionsdaten und das Ereignisprotokoll.
* Bei dem Ereignisprotokoll und den Positionsdaten können Einträge nicht nachträglich bearbeitet oder gelöscht werden. Das soll die Integrität der Daten sicherstellen.
### 2. Iteration: Context Map
* Der Hauptverantwortliche wird als Aggregat und Entity aufgelöst und in noch nicht entschiedener Form in das Aggregat der Bezugsperson integriert.
* Die REST API wurde analog zum RESTbucks Beispiel von Oliver Drotbohm, bzw. spring.io, initial aufgestellt.
## 02.11.2018
### 0. Iteration: Spring Boot Implementation
* Mithilfe von JPA Notation das Geschäftsmodell abgebildet für DVP, Bezugsperson und Hauptverantwortlichen.
* Dabei viel auf, dass der Hauptverantwortliche als eigene Instanz nicht sehr sinnvoll ist.
### 1. Iteration: Context Map
* Einwilligung wurde in das Aggregat der DVP aufgenommen, da sie über die DVP referenziert werden kann und als aggregatloses Value-Object nicht DDD konform ist.
* Hauptverantwortlicher zu Aggregat umformuliert.
* Wir haben keine Services identifizieren können.
## 26.10.2018
### 0. Iteration: Context Map
* Aggregat: DVP
* Aggregat: Bezugsperson
* Entity: Hauptverantwortlicher
* Value Object: Einwilligung