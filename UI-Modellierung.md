# Erläuterung

Wir haben uns dafür entschieden, als UI-Paradigma auf SPA (Single Page Application) Components zurückzugreifen. Diese bieten eine Vielfalt von Integrationsmöglichkeiten und eignen sich gut für Frontends mit hoher Interaktivität. Außerdem sagt uns die hohe Wiederverwertbarkeit dieser Komponenten im Kontext unserer Domain zu.

Die einzelnen SPA Components werden im folgenden inhaltlich illustriert. Dabei haben wir auf ein komplett style-neutrales Vorgehen Wert gelegt, da das etwaige Styling nicht von einzelnen Teams entschieden werden kann, sondern durch einen Produktweiten StyleGuide gesteuert werden würde.

# SPA Components

## Navigation
Die Navigationsleiste beinhalted alle Unterpunkte, die eine Bezugsperson beim Interagieren mit unseren Microservices benötigt.

![Navigation](https://i.imgur.com/Un94rUs.png)
## DVP Anlegen/Bearbeiten Formular
Eine DVP kann mit diesem Formular in das System eingepflegt werden. Wer die DVP hinzufügt ists noch nicht geklärt.

![DVP Anlegen/Bearbeiten Formular](https://i.imgur.com/s6HQuTW.png)
## DVP Löschen
Vor dem Löschen wird noch einmal gefragt.

![DVP Löschen](https://i.imgur.com/rsvwM3X.png)
## Einwilligungen
Die Einwilligungen können auf dieser Seite für einzelne Funktionen gegeben bzw. entzogen werden. Eine offene Frage hierbeis ist, wie gewährleistet werden kann, dass die DVP tatsächlich den Funtkionen zustimmt.

![Einwilligungen](https://i.imgur.com/0RcY2Wf.png)
## AsI Anlegen/Bearbeiten Formular
Das Formular zum Anlegen bzw. Bearbeiten eines neuen Accounts ist fast identisch. Für das Anlegen eines neuen Accounts fehlt das Passwort.

![AsI Anlegen/Bearbeiten Formular](https://i.imgur.com/43no6cv.png)
## Kalender
Auf dem Kalender können Termine eingesehen, angelegt, bearbeitet und gelöscht werden. Diese SPA Komponente umfasst weitere visuelle Interaktions-Elemente, wie z.B. ein sich öffnendes Dialogfenster bei dem dann ein neuer Einträge angelegt werden kann. Diese sind ebenfalls Teil der SPA Component.

![Kalender](https://i.imgur.com/RkNqbu2.png)
