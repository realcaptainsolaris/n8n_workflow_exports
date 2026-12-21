# n8n Workflow-Exporte

Dieses Repository enthält die Workflow-JSON-Dateien zum Buch **n8n verstehen und professionell einsetzen** von Bernd Fischer. Sie können die Beispiele in Ihrer eigenen n8n-Instanz importieren, untersuchen und für Übungen verändern.

## Dateien herunterladen

Öffnen Sie das [Repository auf GitHub](https://github.com/realcaptainsolaris/n8n_workflow_exports). Über **Code → Download ZIP** laden Sie alle Dateien herunter. Entpacken Sie das Archiv auf Ihrem Rechner. Einzelne JSON-Dateien können Sie auch direkt auf GitHub öffnen und über die Download-Funktion speichern.

## Workflows importieren

1. Öffnen Sie n8n im Browser und erstellen Sie einen neuen Workflow.
2. Öffnen Sie im Editor das Menü mit den drei Punkten und wählen Sie **Import from File** beziehungsweise **Import JSON**. Die Bezeichnung hängt von der n8n-Version ab.
3. Wählen Sie die gewünschte JSON-Datei aus dem entpackten Ordner.
4. Speichern Sie den Workflow. Prüfen Sie die Node-Konfiguration und richten Sie die benötigten Zugangsdaten ein.
5. Testen Sie den Workflow mit geeigneten Testdaten und kontrollieren Sie die Ergebnisse der einzelnen Nodes.

Die Dateien sind Workflow-Definitionen. Sie installieren damit keine Datenbank und legen keine externen Benutzerkonten an. Verwenden Sie für die Übungen möglichst eine getrennte Testumgebung.

## Zugangsdaten und externe Dienste

Für einige Beispiele benötigen Sie eigene Dienste und Zugangsdaten, etwa für PostgreSQL, OpenAI oder AWS S3. Welche Voraussetzungen gelten, erläutert das jeweilige Buchkapitel.

Legen Sie die benötigten Credentials in n8n selbst an und wählen Sie sie in den betreffenden Nodes aus. Prüfen Sie auch URLs, Datenbanknamen, Bucket-Namen und andere umgebungsspezifische Werte. Die Zugangsdaten Ihrer n8n-Instanz werden durch den JSON-Import nicht eingerichtet.

Bei einer lokalen Docker-Installation bezeichnet `localhost` innerhalb des n8n-Containers den Container selbst. Läuft PostgreSQL in einem anderen Container im selben Docker-Netzwerk, verwenden Sie dessen erreichbaren Dienstnamen als Host. Bei n8n Cloud muss der Datenbankserver aus der Cloud sicher erreichbar sein.

## Unterworkflows verbinden

Einige Beispiele rufen andere Workflows auf. Importieren und speichern Sie zuerst die benötigten Unterworkflows, danach den aufrufenden Workflow. Öffnen Sie im aufrufenden Workflow die Nodes **Execute Sub-workflow** (in älteren Versionen **Execute Workflow**) und wählen Sie die importierten Workflows aus Ihrer eigenen Instanz aus. Prüfen Sie anschließend die Eingabefelder und speichern Sie erneut. Workflow-IDs können sich beim Import ändern.

Beispiele für zusammengehörige Dateien:

| Aufrufender Workflow | Benötigte Unterworkflows |
| --- | --- |
| 28 Kundenimport | 29 Kundendaten validieren |
| 30 Kundenprüfung | 29 Kundendaten validieren |
| 22 Support-Agent | 22.1 Ticketstatus abrufen, 22.2 Kundendaten abrufen |
| 31 Support-Automatisierung | 32 Supportanfrage analysieren, 33 Supportantwort vorbereiten |

## Dateien im Überblick

| Datei |
| --- |
| `01_datenfluss_verstehen.json` |
| `02 Nodes und Daten verstehen.json` |
| `03 - Täglicher Bericht.json` |
| `04 Webhook Kontaktformular.json` |
| `05 Polling.json` |
| `06 Kundennamen formatieren.json` |
| `07 Bestellung verarbeiten.json` |
| `08 Bestellungen entscheiden.json` |
| `09 Kundendaten zusammenführen.json` |
| `10 REST API Grundlagen.json` |
| `11 API Authentifizierung.json` |
| `12 API Pagination.json` |
| `13 Daten aus mehreren Systemen verbinden.json` |
| `14 Dateien herunterladen und verarbeiten.json` |
| `15 Datenbanken mit n8n.json` |
| `16 Code in n8n.json` |
| `17 Robuster API Workflow.json` |
| `18 Zentraler Error Workflow.json` |
| `19 Idempotenter Auftrag.json` |
| `20 Debugging-Labor.json` |
| `21 KI Support-Triage.json` |
| `22.1 Ticketstatus abrufen.json` |
| `22.2 Kundendaten abrufen.json` |
| `22 Support-Agent.json` |
| `23.1 RAG Wissensbasis aufbauen.json` |
| `23.2 RAG Unternehmenswissen abfragen.json` |
| `24 Human in the Loop.json` |
| `25 Sicherer Webhook.json` |
| `26 Prompt Injection.json` |
| `27 Batch-Verarbeitung.json` |
| `28 Kundenimport.json` |
| `29 Kundendaten validieren.json` |
| `30 Kundenprüfung.json` |
| `31 Support-Automatisierung.json` |
| `32 Supportanfrage analysieren.json` |
| `33 Supportantwort vorbereiten.json` |

## Weitere Informationen

* [n8n: Workflows exportieren und importieren](https://docs.n8n.io/build/manage-workflows/export-and-import/)
* [n8n: Unterworkflows aufrufen](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow/)
* [n8n: PostgreSQL-Credentials einrichten](https://docs.n8n.io/integrations/builtin/credentials/postgres/)

Prüfen Sie vor der Aktivierung eines Workflows insbesondere Trigger und schreibende Aktionen. Manche Beispiele verwenden externe APIs oder KI-Modelle, für die Kosten entstehen können.
