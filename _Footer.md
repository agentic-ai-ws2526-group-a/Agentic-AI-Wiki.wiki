# Rebriefing

* Bosch hat einen eigenen Agenten "Ask Bosch" mit welchem die Mitarbeiter Agenten bauen können.
* Dahinter ist ein Katalog hinterlegt mit Frameworks welche Bosch dafür verwendet.

## Aufgabe
* Unsere Aufgabe ist es einen Agent-for-Agent zu bauen, der folgendes macht:
* Welche Agentic AIs sind bei Bosch durch unseren Agent schon vorhanden. Vergangene Vorschläge zu UseCases durch unseren Agenten sollen mit dem aktuellen UseCase verglichen werden ob diese sich ähneln. Damit man dieses wiederverwenden kann bevor ein neues erstellt wird. 
* Falls es noch keinen passenden Agenten gibt, soll unser Agent einen neuen Vorschlag generieren mit den passenden Frameworks zu dem entsprechenden UseCase.
* Unser Agent soll auf verschiedenen Zugriffberechtigungen (auf welche Frameworks kann der Fachbereich zugreifen) der Mitarbeiter achten
* Zusätzlich sollen die vorgeschlagenen Frameworks 
* Die von Bosch bisher verwendeten Frameworks sollen dem Agenten in einem RAG bereitgestellt werden, damit dieser es während der Konversation darauf zugreifen kann
* Die Frameworks in dem RAG sollen durch Webscraping in interavallen angeglichen oder ergänzt werden, falls die Frameworks aktualisiert werden damit die Informationen in dem RAG aktuell bleiben
* Das ganze soll in einem Nutzerfreundlichen UI dargestellt werden, welches anpassbar und skalierbar ist.


## Zu verwendenden Frameworks:
* Google ADK
* Langchain
* Ein drittes Framework ist verpflichtend aber frei wählbar

### Optional
* CrewAI
* n8n

# Fragen
* Wie sieht das mit den Berechtigungen aus? Mit den Users auf bestimmten Daten? Gibt es irgendwelche Einschränkungen welche wir beachten müssen?
* 

