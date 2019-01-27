# The Journey

Es bieten sich verschiedene Optionen, um den Übergang von einem schwer wartbaren Monolithen hin zu Microservices im Hinblick auf die UI zu realisieren:
* Single Page Application als Frontend-Monolith, dass die Microservice-UIs anspricht um Daten abzurufen
    * Würde sich zu einem neuen Bottleneck entwickeln, daher negativ
* Atomic Design: Selbige Probleme
* SCS - Self Contained Systems: 
    * Sehen gut getrennt aus, sind es aber nicht: "Warenkorb" z.B. wird überall verwendet, soll aber nicht jedes mal neu von jedem SCS-Team gebaut werden. 
    * Kein gutes Fundament für User Experience
* DUC - Dynamic UI Composition:
    * Ein Service beschreibt grundrezept der Seite
    * Die anderen Services stellen UI fragments zur verfügung
    * Diese Lösung wurde gewählt

# Challenges
