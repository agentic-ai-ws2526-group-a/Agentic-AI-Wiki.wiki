# Gliederung und Inhalt
### Aufbau nach Design Science Research: https://www.econstor.eu/bitstream/10419/229136/1/iubh-dp-it2020-2.pdf
* Verständnis der Aufgabe
* Lastenheft
* Erläuterung genutzter Frameworks
* Begründung warum diese Frameworks verwendet werden
* Erläuterung und Visualisierung der Logik
* Entwicklungsdokumentation
* Evaluation mit konkreten Testmethoden
* Schlussfolgerung

# Rebriefing: Agent-for-Agent für Bosch

### Kontext
* **Bosch-interner Agent "Ask Bosch":** Ein Tool, mit dem Mitarbeiter eigene Agenten erstellen können.
* **Framework-Katalog:** "Ask Bosch" nutzt einen internen Katalog mit vorgegebenen und freigegebenen Frameworks von Bosch.

### Aufgabe
Entwicklung eines **Agent-for-Agent**, der als übergeordneter Meta-Agent fungiert, um die Erstellung von KI-Agenten bei Bosch zu optimieren.

---

### Funktionsumfang

* **Vergleich und Wiederverwendung:**
    * Soll überprüfen, welche **Agentic AIs** (autonome KI-Agenten) bereits bei Bosch existieren.
    * Vergleicht den aktuellen Use Case mit bereits vorgeschlagenen, um Ähnlichkeiten zu finden.
    * **Ziel:** Vorhandene Lösungen wiederverwenden, um Redundanz zu vermeiden.

* **Generierung neuer Vorschläge:**
    * Wenn kein passender Agent existiert, generiert unser Agent einen neuen Vorschlag.
    * Dieser Vorschlag enthält die passenden Frameworks aus dem internen Katalog für den jeweiligen Use Case.

* **Berücksichtigung von Berechtigungen:**
    * Der Agent muss auf die **Zugriffsrechte der Mitarbeiter** achten.
    * Das bedeutet, er schlägt nur Frameworks vor, auf die der anfragende Mitarbeiter oder dessen Fachbereich Zugriff hat.

* **Datenbasis:**
    * Wir nutzen ein **Retrieval-Augmented Generation (RAG)**-System.
    * Die Datenbasis zu den Frameworks wird durch **Webscraping in regelmäßigen Intervallen** aktualisiert. Dies sichert, dass die Informationen immer aktuell sind.

* **Benutzeroberfläche (UI):**
    * Eine **nutzerfreundliche, anpassbare und skalierbare** UI soll entwickelt werden.

---

### Zu verwendende Frameworks

* **Pflicht:**
    * Google ADK
    * Langchain
    * Ein drittes Framework (frei wählbar)
    * Tavily für Websuche/Webscraping

* **Optional:**
    * CrewAI (mit Langchain ersetzen)
    * n8n -> Immer relevanter, definitiv anschauen (wahrscheinlich zu "Pflicht" verschieben)
    * OpenAI Agent Builder

---

### Offene Fragen

* **Berechtigungen und Datenzugriff:**
    * Wie sind die **Berechtigungen der Mitarbeiter** strukturiert?
    * Gibt es spezielle **Schnittstellen (APIs)**, um diese Berechtigungsinformationen abzufragen?
    * Müssen wir spezifische **Einschränkungen (Policies)** von Bosch beachten, zum Beispiel hinsichtlich des Datenschutzes?
    * Was für Daten bekommen wir von Bosch? Daten zu den Frameworks oder Daten zu den vorhandenen Agenten bei Bosch?
    * Muss der Bosch-Agent erkennen, ob die Frameworks von den vorhandenen Agenten veraltet sind (und eventuell Vorschläge zum Erneuern geben)? => Promptingschritt, Finetuning
    * Wie verläuft die Übergabe unseres Projektes an Bosch? Müssen wir was deployen, oder einfach den Source Code schicken?
    * Bekommen wir OpenAI API Keys von Bosch?
*   * Wie sollte das UI für den Agenten aussehen? Gibt es von BOSCH spezielle Anforderungen wie die Eingabe aussehen sollte?
