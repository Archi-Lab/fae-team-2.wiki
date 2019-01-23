## Resilience

### Was ist das Ziel?
* Optimierung der _mean time between failure_ durch schnelle Wiederherstellung.
* Bei Ausfällen sollen die Auswirkungen auf das System so gut wie möglich beschränkt werden.

Es ist **NICHT** Ziel alle Ausfälle zu verhindern oder Veränderungen zu vermeiden.

### Ausfälle
Ausfälle können alle möglichen Gründe für Verlust von Kunden sein. Z. B. Netzwerkprobleme, Datenbank abgestürzt / überladen, Service2Service-Kommunikation (in Folge von Veränderungen) und weitere.

### Maßnahmen
**Grundvoraussetzungen**
* Continuous delivery pipeline
* Monitoring, Logging und Tracing der Application
* Tests: Unit tests, Integragtion tests, consumer driven contract tests, functional tests, performance tests
* Alles sollte Code sein (einschließlich der Infrastruktur und der CD pipelines)

**Vorbereitung**
* Häufige Backups
* Regelmäßige Neustarts
* _Pre-Production-Environment_ nutzen
* Stress-Test des Production-System

**Reaktion auf Ausfälle**
* Automatisiertes Skalieren des Systems
* Feature toggles

## Observability 

## Disaster Recovery