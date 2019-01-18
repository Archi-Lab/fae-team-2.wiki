# Auswahlkriterien für die Entscheidung zwischen Wohlstrukturierter Monolith oder Microservice
## Organisatorische Strukturen 
Die Teams der Organisation sollten unabhängig voneinander arbeiten können (Stichwort Conway's Law). Einzelne Teams müssen alle benötigten Kompetenzen abdecken. Beim Wechsel zu agilen Strukturen können Organisatorische Schulden entstehen. D.h., dass vorherrschende Zuständigkeiten verteilt werden und somit die Entwicklung an bestimmten Stellen verlangsamt werden kann. 

## Technologieunabhängigkeit 
Verschiedene Microservices können mit unterschiedlichen Sprachen implementiert werden. Dass heißt, dass die Organisation weniger spezifische Kompetenzen erwerben muss.

## Technische Schulden
Nachdem ein wohlstrukturierter Monolith erzeugt wurde, stellt sich die Frage, wie lange die Strukturen erhalten bleiben bzw. wie lange alle Prinzipien eingehalten werden. Die Praxis zeigt, dass dies selten der Fall ist. Aber auch bei Microservices können sich technische Schulden anhäufen, wenn diese nicht regelmäßig abgebaut werden. 

## Individuelle Skalierbarkeit
Die individuelle Skalierbarkeit und Verteilbarkeit von Microservices ist eine großer Pluspunkt. Microservices können effektiver auf erhöhte Lasten reagieren und sind global auf Cloudsysteme verteilbar. Wenn das System allerdings nur lokal arbeiten muss und oder keine Anwendungsfälle denkbar sind, bei denen Lastspitzen entstehen, sind diese Vorteile zu vernachlässigen.

## Entkopplung auf Persistenzebene
Bei Microservices sind die Datenbanken der Microservices getrennt voneinander.

## Technischer organisatorischer Overhead
Aufgrund der Anzahl von Services entsteht ein größerer Aufwand alle Systeme am laufen zu halten. Allerdings gibt es Tools wie Docker und Kubernetes, die diese Aufgaben unterstützten.

## Testing
Ein erheblicher Mehraufwand entsteht durch die Koordination von Tests zwischen den Services. 


# Fallstudie FAE GPS Schuhsohle
## Organisatorische Strukturen
Die kleinen Teamgrößen von agilen Techniken ist ideal für die Hochschulumgebung. Der Verwaltungsaufwand innerhalb der Teams steigt mit zunehmender Zahl. Vor allem bei Studierenden entstehen häufig Terminfindungsprobleme aufgrund der unterschiedlichen Tagespläne einzelner Mitglieder. 

## Technologieunabhängigkeit
Um die Ergebnisse verschiedener Teams vergleichbar zu halten, sollte die selbe Technologie über alle Teams gleich bleiben. Außerdem ist es für die Betreuer einfacher bei Problemen Hilfe zu leisten. Die Technologieunabhängigkeit von Microservices hilft also in der Fallstudie wenig.

## Technische Schulden
Es ist vermutlich einfacher für das nächste Bearbeitungsteam sich in Microservices einzuarbeiten als in Monolithen. Das sollte den Abbau von technischen Schulden und die Erweiterung des Systems vereinfachen. Analog gilt dies, wenn das System später als Open Source Projekt veröffentlicht wird.

## Individuelle Skalierbartkeit
Es ist durchaus denkbar, dass die Verwaltungsservices dieser Subdomäne weniger Last erzeugen als die anderen Microservices.

## Technischer organisatorischer Overhead
Der Overhead wird momentan über Docker geregelt.

## Testing
Das End-to-End-Testing zwischen den Microservices muss geklärt werden.
