# Workshop

## Docker / Container
Der Hauptunterschied von Containern zu virtuellen Maschinen ist, dass nur ein Prozessbaum beschrieben wird und kein komplettes Betriebssystem. Dadurch kann ein schnelles Start/Stop Verhalten erreicht werden.
Es können also viele kleine containerisierte Anwendungen auf einer Maschine und einem Betriebssystem betrieben werden. 

Aufbau von Docker:
* dockerfile: Datei, die die Umgebung definiert (Ausführungsumgebung, Speicherbereich, Dateiformat,...)
* image: Datei, bei deren Ausführung ein docker container entsteht. Auch in Produktionsumgebungen einsetzbar, wenn sorgsam spezifiziert.
* name spaces: Ermöglicht die Einschränkung von sichtbaren Objekten bzw. dem Zugriff auf Systemressourcen für Prozesse .
* union file system: Virtuelles Dateisystem, mit dem mehrere Images übereinander gelegt werden können.
* control groups: dienen dazu Speicher/Rechenleistung/Netzressourcen zu begrenzen 

Ein Vorteil ist, dass Images für verschiedene Anwendungen (bspw. mongoDB, postgres, mysql) bereits existieren und über DockerHub einfach gepullt und verwendet werden können.
Es ist in unserem Projekt sinnvoll eine Containerlösung zu verwenden.

## DevOps
DevOps verbindet die Entwicklung und IT-Operations. Dabei wird ein iteratives Modell verfolgt, das aus Plan, Build, CI, Deploy, Operate und Continious Feedback besteht. 
CI beschreibt eine häufige Integrierung der Arbeit der Entwickler, die durch einen automatisierten Build verifiziert wird.
Für die Automatisierung wird eine CI/CD Pipeline verwendet, die definiert wie die CI/CD abläuft.
Die Verwendung von Pipelines und Docker, um beispielsweise Versionskonflikten zu entgehen (Es muss nur das Image auf dem Server gebaut werden). 
Daher sollen die Docker Images in der Entwicklung, beim Testen und in der Ausführung dieselben sein.

## CI/CD Pipeline
mit entsprechenden Tools (z.b. jenkins) kann der Code auf einer Integration gebaut werden. Dort ist Integrationstesting durchzuführen, bevor es zu einer manuellen abnahme kommt. Anschließend erfolgt ein Kundentest, an dessen Ende bei Zufriedenheit der Kunden die externe Abnahme steht. Es kommt zum Release.

## Orchestration & Service Discorvery

Mehrere Services an einem Stück zu betreiben ist eine automatisierte Skalierung notwendig. 
Dafür bieten sich Technologien zur Orchestrierung, wie Docker Compose oder Kubernetes an. Kubernetes hat hier im Vergleich zu Docker den Vorteil, dass es unabhängig von Technologien und Anbietern nutzbar ist. Außerdem hinkt die Entwicklung von Docker Swarm der von Kubernetes hinterher und bewegt sich in die Richtung von Kubernetes.

Es ist allerdings unwahrscheinlich, dass Container Orchestrierung im Rahmen des Projektes relevant wird.

## Empfehlungen für die Containerisierung
* Exakt ein Microservice in je einen Container, der die Ablaufumgebung beschreibt. So kann ein Dienst unabhängig von anderen skalierbar gemacht werden.
* Subdomänen können in Container zusammengefasst werden, solange diese gleich skalieren.
* Datenbanken in Container auslagern.
* Falls nötig: Ergänzung durch VM beispielsweise für altbackene nicht für Cloud gebaute Software, wie eine umfangreiche Oracle-Datenbank, die schlecht in einem Container unterzubringen ist.
