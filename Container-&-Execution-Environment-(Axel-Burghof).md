# Workshop
## Infrastruktur im Allgemeinen
Infrastruktur lässt sich in drei Schichten unterteilen. Im Zentrum steht _Hardware-Infrastruktur_ wie Netzwerkbandbreite, Betriebssysteme und CPU/Memory. Diese Schicht wird von der _Software-Infrastruktur_ umschlossen, die wiederum Software Stacks, Konfiguration, Sicherheit, Netzwerke und Monitoring/Alerting umfasst. Die äußerste Schicht wird durch die _Operations Services_ dargestellt. Zu diesen zählen u.A. Provisioning, Change Management, Patchmanagament und Support.

Im Laufe der Zeit wurden immer wieder neue Wege gefunden, um Infrastruktur zu realisieren:
* bare metal 
* virtual machines 
* Platform as a service PaaS, Software as a service SaaS, Infrastructure as a Service Iaas 
* virtual private / hybrid cloud 
* container 
* orchestrated clusters (automatisierte Verwaltung mehrerer Container Cluster)
Für unser Projekt ist eine Container-Lösung sinnvoll. Sie verbindet die Abgeschlossenheit einer virtuellen Machine mit schnellem Start/Stop-Verhalten. Der Unterschied zur Virtuellen Machine: es geht darum einen Prozessbaum zu beschreiben, nicht ein komplettes Betriebssystem. Auf Orchestrated Clusters zurückzugreifen würde die Anforderungen übersteigen, die wir an unsere Infrastruktur stellen.

## Docker / Container
* docker: viele kleine containerisierte Anwendungen können auf einer Maschine und einem Betriebssystem betrieben werden. (Schnell, da dann nicht wie bei einer VM immer separierte Betriebssysteme hochgefahren werden müssen.)
* name spaces: Hiermit lassen sich die Sichten der Prozesse einschränken, wo gewünscht
* union file system: Virtuelles Dateisystem, mit dem mehrere Dockerimages übereinander gelegt werden können.
* control groups: dienen dazu speicher/rechenleistung/netzressourcen zu begrenzen 
* dockerfile: Datei, die die Informationen enthält mit denen ein Image gebaut werden kann. 
* image: Datei, bei deren Ausführung ein docker container entsteht. Auch in Produktionsumgebungen einsetzbar, wenn sorgsam spezifiziert.

## DevOps
Konfliktpotential: operations wünschen sich vor Allem Stabilität, developer wollen vor Allem Änderungen realisieren
Devops = Zusammenarbeiten der beiden welten und verstehen der anderen Perspektive.

## CI/CD Pipeline
mit entsprechenden Tools (z.b. jenkins) kann der Code auf einer Integration gebaut werden. Dort ist Integrationstesting durchzuführen, bevor es zu einer manuellen abnahme kommt. Anschließend erfolgt ein Kundentest, an dessen Ende bei Zufriedenheit der Kunden die externe Abnahme steht. Es kommt zum Release.

## Orchestration & Service Discorvery

Um größere Cluster von Containern zu orchestrieren, bieten sich Technologien wie Kubernetes oder Docker Swarm an. Kubernetes ist die bessere Option, da Docker Swarm nicht mehr wirklich weiter entwickelt wird und Docker selbst zunehmend dahin ausgerichtet wird mit Kubernetes zusammenzuarbeiten. 

Es ist allerdings unwahrscheinlich, dass container orchestration im Rahmen des Projektes relevant wird.

## Abschluss

Empfehlung für uns falls wir das Projekt containerisieren:
Exakt einen microservice in je einen container, der die ablaufumgebung beschreibt.
Falls nötig: Ergänzung durch VM z.b. für altbackene nicht für cloud gebaute software wie eine umfangreiche Oracle-Datenbank, die man schlecht in einem container unterbringen kann. 