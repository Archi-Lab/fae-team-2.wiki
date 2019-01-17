# Auswahlkriterien für die Entscheidugn zwischen Wohlstrukturierter Monolith oder Microservice
## Organisatorische Strukturen 
Die Teams der Organisation sollten unabhängig voneinander arbeiten können (Stichwort Conway's Law). Beim Wechsel zu agilen Strukturen können Organisatorische Schulden entstehen. D.h. das vorherschende Zuständigkeiten verteilt werden und somit die Entwicklung an bestimmten Stellen verlangsamt werden kann.
## Technologieunabhängigkeit 
Verschiedene Microservices können mit unterschiedlichen Sprachen implementiert werden. Dass heißt, dass die Organisation weniger spezifische Kompetenzen erwerben muss.
## Technische Schulden
Nachdem ein wohlstrukturierter Monolith erzeugt wurde, stellt sich die Frage, wie lange die Strukturen erhalten bleiben bzw. wie lange alle Prinzipien eingehalten werden. Die Praxis zeigt, dass dies sellten der Fall ist. Aber auch bei Microservices können sich technische Schulden anhäufen, wenn diese nicht regelmäßig abgebaut werden. 
## Individuelle Skalierbartkeit
Die Individuell Scalierbarkeit und Verteilbarkeit von Microservices ist eine großer Pluspunkt. Microservices können effektiver auf erhöte Lasten reagieren und sind global auf cloudsysteme verteilbar. Wenn das System allerdings nur lokal arbeiten muss und oder keine Anwendungsfälle denkbar sind, bei denen Lastspitzen entstehen sind diese Vorteile zu vernachlässigen.
## Entkopplung auf Persistenzebene

## Organisatorischer Overhead
Aufgrund der Anzahl von Services entsteht ein größerer Aufwand alle Systeme am laufen zu halten. Allerdings gibt es Tools wie Docker und Kubernetes, die diese Aufgaben unterstützten.
## Testing
Ein erheblicher mehraufwand entsteht durch die Koordination von Tests zwischen den Services. 
# Fallstudie FAE GPS Schuhsohle