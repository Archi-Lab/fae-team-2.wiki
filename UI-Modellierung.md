# 1.Iteration

Das UI-Konzept wurde im Hinblick auf _Dynamic UI Composition_ (DUC) überarbeitet. Generell wird dieses Konzept als sinnvoll für die Umsetzung in allen Domänen betrachtet. Dies hat den Ursprung in den Überlappungen zwischen den Microservices. Beispielsweise bei der Bezugsperson, die prinzipiell einheitliche Informationen der Subdomänen DVP, Ungewöhnliche Route draußen, Behebung einer Notlage und unter Umständen auch ungewöhnliches Verhalten erhalten kann.
Generell sehen wir hier parallelen zu dem Konzept der Headful Microservices.

Für die Umsetzung der DUC würden wir ein _Template_ - Team und einen _Navigation_ - MS vorschlagen:

Das Template-Team würde aufgrund einer zentralen Anordnung von Fragmenten sinnvoll sein.
Der Navigation Microservice ist im Zusammenhang der komplexen Aufgabe der Navigationsstruktur sinnvoll. Außerdem sollte die Navigation einheitlich angepasst und verändert werden können.

Fragmente:
 
* DVP Anlegen/Bearbeiten Formular
* DVP Löschen
* Einwilligungen
* AsI Anlegen/Bearbeiten Formular
* Kalender

# 0.Iteration

Wir haben uns dafür entschieden, als UI-Paradigma auf SPA (Single Page Application) Components zurückzugreifen. Diese bieten eine Vielfalt von Integrationsmöglichkeiten und eignen sich gut für Frontends mit hoher Interaktivität. 

Die einzelnen SPA Components werden im folgenden inhaltlich illustriert. Dabei haben wir auf ein komplett style-neutrales Vorgehen Wert gelegt, da das etwaige Styling nicht von einzelnen Teams entschieden werden kann, sondern durch einen Produktweiten StyleGuide gesteuert werden würde.

# SPA Components

## Navigation
Die Navigationsleiste beinhalted alle Unterpunkte, die eine Bezugsperson beim Interagieren mit unseren Microservices benötigt.

![Navigation](https://i.imgur.com/Un94rUs.png)
## DVP Anlegen/Bearbeiten Formular
Eine DVP kann mit diesem Formular in das System eingepflegt werden. Wer die DVP hinzufügt ist noch nicht geklärt.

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
