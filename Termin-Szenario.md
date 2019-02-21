# Szenario Clientsicht (Hypermedia)

Das folgende Szenario sollte mit der REST-API umgesetzt werden:
* Eine Bezugsperson (BP) für eine DVP weiß, dass diese morgen früh zum Arzt gehen muss. Weil die DVP diesen Arzt noch nicht kennt, wird sie die DVP dorthin begleiten.
* Um Warnungen zu vermeiden, legt sie im Web-Interface des Systems einen Kalendereintrag (für den Folgetag 8:00 – 12:00)
für die DVP an. Sie gibt zusätzlich den Namen und die Adresse des Arztes an.
* Am Folgetag kann die BP die DVP zu ihrem Arzttermin begleiten. Es werden keine Warnungen über Notlagen vom System „Ungewöhnliche Orte“ ausgegeben. 

## Version 2 (aktueller Stand)

### Voraussetzungen
* Die betreffende DVP existiert bereits.
* Die Bezugsperson, die den Termin erstellen möchte existiert bereits und hat die Berechtigung, die DVP zu verwalten.
* Der Kalender _Arzttermine_ ist für die DVP bereits angelegt.

### Ablauf
* Die Verwaltung der DVP müsste 
* Der Kalendereintrag muss erstellt. Die Bezugsperson müsste also den Kalender der DVP öffnen (GET /k/{k-id}

![szenario_v2](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/Szenario-Termin anlegen%20mit%20Ort%20(REST)_v2.png)

## Version 1

_TODO: Beschreibungstext_

![Szenario mit Hypermedia](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/Szenario-Termin_anlegen_mit_Ort_(REST)_v2.png)

|Ressource |Effekt |
|-|-|
| self| Nach dem Login erhält die AsI eine Übersicht über alle mit ihr verknüpften DVP. |
| dvp| Sie wählt die DVP aus, für die sie einen Kalendereintrag erstellen möchte| 
| calendar| Die AsI öffnet den Kalender der DVP.| 
| create|Die AsI erhält ein Formular, um die Eckdaten (Zeit, Betreff, **Ort**, ect.) einzutragen.| 
| store|Die AsI kann den Termin speichern. Die ins Formular eingetragenen Daten werden gespeichert.| 

### Szenario REST

![Szenario als REST](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/termin-szenario-rest.png)