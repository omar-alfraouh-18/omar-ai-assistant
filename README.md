\# Omar AI Assistant



Ein selbst gehosteter KI-Assistent auf Basis von n8n

mit Integration von Telegram, OpenAI, Gmail und

Google Calendar.



\## Projektübersicht



Omar AI Assistant ist ein eigenständig entwickeltes

Softwareprojekt zur Automatisierung alltäglicher

Aufgaben mithilfe künstlicher Intelligenz.



Das Ziel des Projekts ist es, verschiedene digitale

Dienste über eine zentrale, benutzerfreundliche

Telegram-Schnittstelle miteinander zu verbinden.



Der Assistent ermöglicht die Verwaltung von Terminen,

die Suche nach E-Mails sowie das Speichern und Abrufen

persönlicher Informationen durch natürliche Sprache.



\## Funktionen



\- KI-gestützte Kommunikation über Telegram

\- Suche und Abruf von E-Mails

\- Integration mehrerer Google-Kalender

\- Zusammenführung von Universitäts-, Arbeits- und

&#x20; privaten Terminen

\- Erstellung persönlicher Kalendereinträge

\- Änderung bestehender Termine

\- Löschen persönlicher Termine

\- Benutzerbestätigung vor Kalenderänderungen

\- Kurzzeitgedächtnis für laufende Konversationen

\- Persistente Speicherung persönlicher Informationen

\- Unterstützung von Deutsch, Englisch und Arabisch

\- Berücksichtigung von Zeitzonen und Zeitumstellungen

\- Zugriffskontrolle anhand der Telegram Chat-ID



\## Verwendete Technologien



| Technologie | Einsatzbereich |

|---|---|

| n8n | Workflow-Automatisierung |

| OpenAI | KI-Agent und Sprachverarbeitung |

| Telegram Bot API | Benutzerschnittstelle |

| Google Calendar API | Terminverwaltung |

| Gmail API | E-Mail-Suche und -Abruf |

| OAuth 2.0 | API-Authentifizierung |

| JavaScript | Logik und Eingabevalidierung |

| n8n Data Tables | Persistente Datenspeicherung |

| Docker | Self-Hosting |

| Cloudflare Tunnel | HTTPS- und Webhook-Anbindung |

| Git / GitHub | Versionsverwaltung |



\## Systemarchitektur



```mermaid

flowchart TD

&#x20;   U\[Benutzer] <--> T\[Telegram Bot]

&#x20;   T --> V\[Zugriffskontrolle]

&#x20;   V --> A\[AI Agent]

&#x20;   A <--> L\[OpenAI]

&#x20;   A <--> G\[Gmail API]

&#x20;   A <--> C\[Google Calendar API]

&#x20;   A <--> M\[Konversationsgedächtnis]

&#x20;   A <--> D\[Persistenter Speicher]

&#x20;   A --> W\[Kalender-Subworkflows]

&#x20;   W --> H\[Benutzerbestätigung]

&#x20;   H -->|Bestätigt| C

&#x20;   H -->|Abgelehnt| X\[Vorgang abbrechen]

&#x20;   A --> T

```



\## Human-in-the-Loop



Ein zentraler Bestandteil des Projekts ist die

kontrollierte Ausführung von Aktionen.



Vor dem Erstellen, Ändern oder Löschen eines

Kalendereintrags erhält der Benutzer eine

Bestätigungsanfrage über Telegram.



Erst nach ausdrücklicher Zustimmung wird die

entsprechende Aktion ausgeführt.



Wird die Anfrage abgelehnt, bleibt der Kalender

unverändert.



\## Sicherheit und Datenschutz



\- Zugriffskontrolle für autorisierte Telegram-Chats

\- Validierung von Eingabedaten

\- Benutzerbestätigung vor Kalenderänderungen

\- Trennung von privaten und beruflichen Kalendern

\- Authentifizierung über OAuth 2.0

\- Ausschluss privater Zugangsdaten aus dem Repository



\## Repository-Struktur



```text

omar-ai-assistant/

├── workflows/

│   ├── main-workflow.json

│   ├── create-event.json

│   ├── update-event.json

│   └── delete-event.json

├── docs/

│   └── workflow-setup.md

├── screenshots/

├── .env.example

├── .gitignore

└── README.md

```



\## Installation und Konfiguration



Informationen zur Einrichtung und Konfiguration

befinden sich in der folgenden Dokumentation:



\[Workflow Setup](docs/workflow-setup.md)



Die veröffentlichten Workflows wurden für die

öffentliche Bereitstellung bereinigt.



Private Zugangsdaten, persönliche Informationen

und kontospezifische Identifikatoren sind nicht

Bestandteil des Repositorys.



Vor der Inbetriebnahme müssen eigene Zugangsdaten

konfiguriert und die Integrationen getestet werden.



\## Projektstatus



Funktionsfähiger persönlicher Prototyp und

eigenständig entwickeltes Portfolio-Projekt.



Dieses Repository dokumentiert die implementierten

Kernfunktionen des Assistenten.



Die bereinigten Workflow-Exporte wurden strukturell

geprüft, jedoch noch nicht separat in einer neuen

n8n-Umgebung getestet.



\## Lernziele und erworbene Kenntnisse



Im Rahmen dieses Projekts konnte ich praktische

Erfahrungen in folgenden Bereichen sammeln:



\- Integration externer APIs und Schnittstellen

\- Entwicklung KI-gestützter Anwendungen

\- Workflow-Automatisierung

\- Modulare Systemarchitektur

\- Datenverarbeitung und persistente Speicherung

\- Authentifizierung und Zugriffskontrolle

\- Eingabevalidierung und Fehlerbehandlung

\- Self-Hosting mit Docker

\- Technische Dokumentation


## Einblicke in das Projekt

### Hauptworkflow – KI-Assistent

![Hauptworkflow](screenshots/01-main-workflow.png)

### Erstellung eines Kalendereintrags

![Termin erstellen](screenshots/02-create-event.png)

### Änderung eines Kalendereintrags

![Termin ändern](screenshots/03-update-event.png)

### Löschen eines Kalendereintrags

![Termin löschen](screenshots/04-delete-event.png)

### Praxisbeispiel – Terminübersicht über Telegram

Der Assistent ruft Informationen aus mehreren
Kalendern ab und erstellt eine gemeinsame
Terminübersicht.

![Telegram Demo](screenshots/05-telegram-demo.png)

### Praxisbeispiel – Human-in-the-Loop

Vor einer Kalenderänderung muss der Benutzer
die Aktion ausdrücklich bestätigen oder ablehnen.

![Benutzerbestätigung](screenshots/06-human-approval.png)



\## Autor



\*\*Omar Al Farouh\*\*



Software-Engineering-Student



Hochschule Wiener Neustadt (HWN), Österreich



Interessenschwerpunkte:

Softwareentwicklung, künstliche Intelligenz,

API-Integration und Automatisierung.

