# Auditunterlagen vorbereiten

Browserbasierte Maske zum Einlesen von Audit-Quelldateien, Prüfen der Stammdaten und Befüllen ausgewählter DOCX-Vorlagen.

## Bedienung

1. Beauftragung, Kundeninformation und Kalkulation auswählen.
2. Vorgeschlagene Stammdaten kontrollieren und bei Bedarf ändern.
3. ISO/IEC 27001 und/oder BNetzA auswählen. Bei BNetzA 1a, 1b oder beides angeben.
4. Leere DOCX-Vorlagen auswählen und das ZIP erstellen.

Die Vorlagen werden anhand des Dateinamens gefiltert. BNetzA-Formulare mit 1a/1b-Kennung werden entsprechend der Auswahl aufgenommen. Die Zusatzformulare A50F207 und A50F221 werden nur bei aktivierter ISO/IEC 27001 berücksichtigt.

## Formate und Verarbeitung

- Quelldateien: PDF, DOCX sowie XLS/XLSX/XLSM. Die Erkennung schlägt Werte vor; alle Felder bleiben bearbeitbar.
- Vorlagen: DOCX. Die Anwendung ergänzt erkannte Platzhalter und leere Tabellenfelder. Eine Kopfzeile wird ergänzt, wenn in einer Vorlage noch keine vorhanden ist.
- DOC-Dateien werden im ZIP-Protokoll als ausgelassen aufgeführt. Bitte vorher in Word als DOCX speichern.
- Auditbewertungen, Feststellungen, Freigaben und andere Audit-Ergebnisse bleiben offen.
- Ein Erstellungsprotokoll im ZIP dokumentiert aufgenommene und ausgelassene Dateien.

Die Erkennung der Vorlagen und Felder ist regelbasiert. Vor der Verwendung müssen alle erzeugten Dokumente fachlich geprüft werden.

## Datenschutz

Quelldateien und Vorlagen werden im Browser verarbeitet. Sie werden nicht an diesen Code oder einen Server übertragen. Die Seite lädt JavaScript-Bibliotheken von jsDelivr und cdnjs; diese CDNs erhalten dabei übliche Verbindungsmetadaten, aber keine ausgewählten Dateien.

Dieses öffentliche Repository enthält nur den Anwendungscode und keine Auditvorlagen oder Kundendaten.

## Vorschau / Veröffentlichung

Der Workflow veröffentlicht nicht automatisch bei Änderungen. Für eine Veröffentlichung in GitHub Pages:

1. Im Repository den Reiter **Actions** öffnen.
2. **Publish audit app to GitHub Pages** auswählen.
3. **Run workflow** starten.
4. Nach erfolgreichem Lauf die bereitgestellte Seiten-URL im Workflow-Ergebnis öffnen.

Die GitHub-Pages-Seite dieses öffentlichen Repositorys ist öffentlich erreichbar. Quelldateien und Vorlagen werden trotzdem nur im Browser verarbeitet und nicht hochgeladen.
