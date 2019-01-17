# Auswahlkriterien für die Entscheidugn zwischen Wohlstrukturierter Monolith oder Microservice
## Organisatorische Strukturen 
Die Teams der Organisation sollten unabhängig voneinander arbeiten können (Stichwort Conway's Law). Einzelne Teams müssen alle benötigten Kompetenzen abdecken. Beim Wechsel zu agilen Strukturen können Organisatorische Schulden entstehen. D.h. das vorherschende Zuständigkeiten verteilt werden und somit die Entwicklung an bestimmten Stellen verlangsamt werden kann. 
## Technologieunabhängigkeit 
Verschiedene Microservices können mit unterschiedlichen Sprachen implementiert werden. Dass heißt, dass die Organisation weniger spezifische Kompetenzen erwerben muss.
## Technische Schulden
Nachdem ein wohlstrukturierter Monolith erzeugt wurde, stellt sich die Frage, wie lange die Strukturen erhalten bleiben bzw. wie lange alle Prinzipien eingehalten werden. Die Praxis zeigt, dass dies sellten der Fall ist. Aber auch bei Microservices können sich technische Schulden anhäufen, wenn diese nicht regelmäßig abgebaut werden. 
## Individuelle Skalierbartkeit
Die Individuell Scalierbarkeit und Verteilbarkeit von Microservices ist eine großer Pluspunkt. Microservices können effektiver auf erhöte Lasten reagieren und sind global auf cloudsysteme verteilbar. Wenn das System allerdings nur lokal arbeiten muss und oder keine Anwendungsfälle denkbar sind, bei denen Lastspitzen entstehen sind diese Vorteile zu vernachlässigen.
## Entkopplung auf Persistenzebene

## Technischer organisatorischer Overhead
Aufgrund der Anzahl von Services entsteht ein größerer Aufwand alle Systeme am laufen zu halten. Allerdings gibt es Tools wie Docker und Kubernetes, die diese Aufgaben unterstützten.
## Testing
Ein erheblicher mehraufwand entsteht durch die Koordination von Tests zwischen den Services. 
# Fallstudie FAE GPS Schuhsohle
## Organisatorische Strukturen
Die kleinen Teamsgrößen von agilen Techniken ist ideal für die Hochschulumgebung. Der Verwaltungsaufwand innerhalb der Teams steigt mit zunehmder Zahl. Vor allem bei Studierenden entstehen häufig Terminfindungsprobleme aufgrund der unterschiedlichen Tagespläne einzelner Mitglieder. 
## Technologieunabhängigkeit
Um die Ergebnisse verschiedener Teams vergleichbar zu halten sollte die selbe Technologie über alle Teams gleich bleiben. Außerdem ist es für die Betreuer einfacher bei Problemen Hilfe zu leisten. Die Technologieunabhängigkeit von Microservices hilft also in der FAllstudie wenig.
## Technische Schulden
Es ist vermutlich einfacher sich in 
## Individuelle Skalierbartkeit
Es ist durchaus denkbar, dass die Verwaltungsservices von Team zwei weniger Last erzeugen als die anderen Microservices.
## Entkopplung auf Persistenzebene
????
## Technischer organisatorischer Overhead
Der Overhead wird über Docker geregelt. ????
## Testing
Das End to End testing zwischen den Microservices muss geklärt werden.
## Open Source
