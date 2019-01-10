## Wieso Micro Frontends
* Teamgröße
* Skalierbarkeit
* Wartbarkeit
## Wiederverwendbare Komponenten
* Decomposed UI
** Besteht aus Bestandteilen aus allen MS
* Shared UI
** Teams können eigene UI Komponenten entwerfen, die in einem UI an unterschiedlichen Stellen eingesetzt werden können (Beispiel Widgets)
* Re-use versus decomposition
** Je fachspezifischer eine Komponente wird, desto schwieriger wird eine Wiederverwendbarkeit
** Nicht komplizierter machen, als es nötig ist.
** Wiederverwendbarkeit nur wenn erfüllt ist: Same Bounded Context? - JA -> Same Users and NEeds? - Ja -> Cost of Coupling? --> Kann Technologieabhängigkeiten mit sich bringen
![reuse vs decomposition](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/ui-reuse-decomposition.png)
* use before reuse
## API vs BFF
* Fachlichkeit ist das Stabilste was man hat --> Service API ist wichtig!
* BFF dürfen keine Business Logik beinhalten --> Dienen nur der Zusammenführung von Komponenten
![bff](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/ui_backend_bff.png)

## Implementierung
* Frontends to Backends
** Mehr Datenverkehr
* Backend direct
** Weniger Datenverkehr
** Asynchron
## Aspekte
* _Headful_ MS
![headful microservices](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/headful_ms.png)
** Der Klärungsbedarf sinkt
** Weniger Teams, weniger Abhängigkeiten dazwischen
** Aber: Technologieabhängigkeit zwischen den Teams
** Flaschenhals, wenn ein UI Team alle Teams bedienen müsste

![ui comparison](https://github.com/Archi-Lab/fae-team-2/wiki/ressources/ui_comparison.png)