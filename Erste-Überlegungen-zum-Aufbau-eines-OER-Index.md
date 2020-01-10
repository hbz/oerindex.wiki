Ziel des Projekts ist der Aufbau eines Index von Open Educational Resources (OER) im Hochschulbereich (zunächst) mit Fokus auf den deutschsprachigen Raum. Angeknüpft wird an die Vorarbeiten von Matthias Andrasch, siehe https://github.com/programmieraffe/oerhoernchen20. Es werden zunächst allein Metadaten plus Verlinkung auf OER indexiert und keine Volltexte. 

Der Index selbst soll offen sein und zwar in Bezug auf sämtliche Aspekte und die gesamte Prozesskette:

- Lizenzierung der Metadaten
- Metadatenschema und Index-Schema
- Harvesting und Datentransformation
   - Übersicht der indexierten Quellen
   - die Methode des Einsammelns (Crawling, OAI-PMH etc.)
   - die Überführung in ein einheitliches Indexformat (Datentransformationstool plus Konfiguration)
- offene API zur Abfrage des Index

# Umsetzung

## Harvesting, Transformation und Indexierung der Daten mit Metafacture

Metafacture: https://github.com/metafacture/metafacture-core

Momentan ist die Nutzung von Metafacture nicht besonders komfortabel, eine Morph-Datei zur Konfiguration muss zu Zeit noch in XML geschrieben werden. Mit [Metafacture-Fix](https://github.com/metafacture/metafacture-fix) wurden Anstrengungen begonnen, eine einfache nicht-stream-basierte Sprache für die Konfiguration zu verwenden. Zudem soll auf Basis von Metafacture-Fix eine Weboberfläche ("Playground") zum Ausprobieren von Metafacture-Prozessen entwickelt werden. Beide Projekte (oer-index und metafacture-fix) sollen sich in ihrer Umsetzung gegenseitig befruchten. 

Ziel: ein Tool plus Weboberfläche, mit dem Quellen, Harvestingmethode und Transformation konfiguriert und dokumentiert werden können um leicht von Dritten für weitere Quellen nachgenutzt und angepasst werden zu können.

## Index und API

Der Index wird auf Elasticsearch basieren, was die leichte Bereitstellung einer mächtigen offenen API ermöglicht, vgl. die [lobid](https://lobid.org)-Dienste. Jede einzelne Quelle soll nach Bedarf für eine Recherche zu- oder abgeschaltet werden können.

Anmerkung: Da Metafacture modular aufgebaut ist und die Indexierung in verschiedene Umgebungen unterstützt, kann ohne Probleme derselbe Prozess nachgenutzt werden, um den OER-Index mit Solr laufen zu lassen (siehe zum Beispiel die beiden Indexing Plugins für [Elasticsearch](https://github.com/metafacture/metafacture-core/tree/master/metafacture-elasticsearch) und [Solr](https://github.com/metafacture/metafacture-solr-plugin).

## Rechercheoberfläche

Auf Basis der offenen API kann der Index in verschiedene Dienste eingebunden werden. Eine Rechercheoberfläche sollte direkt angeboten werden, um den Funktionsumfang des Index zu zeigen.

# Herausforderungen

- Deduplizierung