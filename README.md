# HIWI – KI-Studienassistenz Wirtschaft

**Dein digitaler Studienassistent für Wirtschaft an der Universität Hildesheim.**

`Public Beta` · `Version 0.1.0` · `Dezember 2026`

## HIWI ausprobieren

### [→ HIWI starten](https://chat-ai.academiccloud.de/chat?import=https://raw.githubusercontent.com/a7hap1/HIWI/main/HIWI.json)

Die Nutzung erfolgt über Chat AI der GWDG (Academic Cloud). Für die Nutzung ist ein entsprechender Academic-Cloud-Zugang erforderlich.

## Was ist HIWI?

HIWI ist ein KI-gestützter Studienassistent der Abteilung Wirtschaftswissenschaft, Entrepreneurship und ihre Didaktik (WE-Did) an der Universität Hildesheim.

HIWI unterstützt Studierende und Mitarbeitende dabei, sich im Studium zurechtzufinden, relevante Informationen zu finden und fundierte Entscheidungen zur Organisation ihres Studiums zu treffen.

Das Angebot richtet sich insbesondere an:

- Studierende des Faches Wirtschaft im Lehramt,
- Studierende der Studienvariante Wirtschaft Plus (B.Sc.),
- Studieninteressierte,
- Lehrende und Mitarbeitende, die Informationen zu den wirtschaftswissenschaftlichen Studienangeboten benötigen.

## Was kann HIWI?

HIWI unterstützt unter anderem bei Fragen zu:

- Studien- und Prüfungsordnungen,
- Pflicht- und Wahlmodulen,
- Studienverlaufsplanung,
- Inhalten von Lehrveranstaltungen,
- Prüfungsmodalitäten,
- Betriebspraktika,
- organisatorischen Abläufen,
- individuellen Interessen und Möglichkeiten der Studiengestaltung.

### Beispielfragen

- Welche Module sollte ich im ersten Semester belegen?
- Welche Wahlmodule passen zu meinem Interesse an Entrepreneurship?
- Wie oft darf ich eine nicht bestandene Klausur wiederholen?
- Welche Voraussetzungen muss ich für mein Betriebspraktikum erfüllen?
- Was muss ich beachten, wenn ich im Krankheitsfall nicht an einer Prüfung teilnehmen kann?

## Wie funktioniert HIWI?

HIWI basiert auf einem Large Language Model (LLM), das mithilfe von Retrieval-Augmented Generation (RAG) auf eine kuratierte Wissensbasis zugreifen kann.

Im Unterschied zu einem allgemeinen KI-Chatbot kann HIWI dadurch gezielt Informationen aus universitätsspezifischen Dokumenten abrufen und in seine Antworten einbeziehen.

Die Wissensbasis umfasst unter anderem Studienordnungen, Prüfungsordnungen, Modulbeschreibungen und weitere Informationen der Universität Hildesheim.

**Stand der Wissensbasis: Oktober 2026.**

## Technische Architektur

| Komponente | Implementierung |
|---|---|
| Benutzeroberfläche | GWDG Chat AI |
| Sprachmodell | DeepSeek V4.1 Flash 1017 |
| Wissensbasis | GWDG Arcana |
| Retrieval | Tool-basiertes RAG |
| Konfiguration | HIWI.json |
| Versionsverwaltung | GitHub |

Die in diesem Repository bereitgestellte JSON-Datei enthält die Persona-Konfiguration, den Systemprompt, die Modellparameter sowie die Verknüpfung mit der Wissensbasis. Die Quelldokumente selbst werden nicht in diesem Repository gespeichert.

## Grenzen des Systems

HIWI befindet sich in der öffentlichen Betaphase und wird kontinuierlich weiterentwickelt.

Auch bei Verwendung einer kuratierten Wissensbasis können KI-generierte Antworten fehlerhaft, unvollständig oder missverständlich sein. Quellenangaben sollten insbesondere bei prüfungsrechtlich relevanten Fragen überprüft werden.

HIWI ersetzt weder die persönliche Fachstudienberatung noch rechtsverbindliche Auskünfte der zuständigen universitären Stellen.

Informationen zu Nebenfächern sind derzeit nicht systematisch in der Wissensbasis enthalten.

## Datenschutz und Urheberrecht

- Bitte keine privaten, personenbezogenen oder vertraulichen Informationen eingeben.
- Keine vollständigen urheberrechtlich geschützten Texte hochladen, sofern keine entsprechende Berechtigung vorliegt.
- Die Datenschutz- und Nutzungsbestimmungen der Academic Cloud sind zu beachten.

## Feedback

HIWI ist ein lernendes Entwicklungsprojekt im Sinne einer kontinuierlichen Verbesserung seiner Konfiguration und Wissensbasis.

Rückmeldungen zu fehlerhaften Antworten, fehlenden Informationen oder Verbesserungsvorschlägen sind ausdrücklich erwünscht.

Bitte übermittle bei Rückmeldungen keine personenbezogenen Daten oder vertraulichen Gesprächsinhalte.

## Versionshistorie

### Version 0.1.0 – Dezember 2026

- Erste öffentliche Betaversion
- Integration von DeepSeek V4.1 Flash 1017
- Anbindung einer kuratierten Wissensbasis über GWDG Arcana
- Spezialisierter Systemprompt für die Studienassistenz
- Quellenorientierte Beantwortung studienbezogener Fragen
- Initiale Funktionstests des Retrieval-Mechanismus

## Projektverantwortung

Universität Hildesheim

Wirtschaftswissenschaft, Entrepreneurship und ihre Didaktik (WE-Did)

[www.uni-hildesheim.de/wedid/](https://www.uni-hildesheim.de/wedid/)

## Weiterführende Informationen

- [GWDG Chat AI](https://chat-ai.academiccloud.de/)
- [Dokumentation zu Chat AI Personas](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/features/personas/index.html)
- [GWDG Chat AI Personas – GitHub](https://github.com/gwdg/chat-ai-personas)
