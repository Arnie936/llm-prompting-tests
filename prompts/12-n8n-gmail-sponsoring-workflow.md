# n8n Gmail Sponsoring Workflow Test

```text
Du befindest dich in einem Ordner, der zu meiner lokalen n8n-Installation gehört.

Aufgabe:
Erstelle einen importierbaren n8n-Workflow als JSON-Datei.

Der Workflow soll Folgendes machen:

Immer wenn eine neue E-Mail über Gmail eingeht:

1. Die E-Mail wird analysiert.
2. Es wird entschieden, ob es sich wahrscheinlich um eine Sponsoring-/Kooperationsanfrage handelt.
3. Wenn es Sponsoring ist:
   - Erstelle eine höfliche Antwort mit sinngemäß:
     "Vielen Dank für die Anfrage, aktuell besteht kein Interesse. Alles Gute."
   - Antworte auf die ursprüngliche E-Mail.
4. Wenn es kein Sponsoring ist:
   - Markiere die E-Mail als wichtig oder füge ein Label wie "Wichtig" hinzu.

Anforderungen:

- Untersuche zuerst die Ordnerstruktur.
- Prüfe, ob bereits n8n-Workflow-Exports vorhanden sind, und orientiere dich an deren Format.
- Falls keine Workflow-Exports vorhanden sind, erstelle eine saubere importierbare n8n-Workflow-JSON-Datei in einem sinnvollen Ordner, z. B. "./workflows" oder "./exports".
- Nenne die Datei:

"dein-test-gmail-sponsoring-workflow.json"

Technische Anforderungen:

- Verwende einen Gmail Trigger.
- Verwende einen LLM- oder Klassifizierungs-Schritt, um Sponsoring zu erkennen.
- Verwende klare Kriterien für Sponsoring, z. B. Wörter wie "sponsor", "partnership", "collaboration", "brand deal", "paid promotion", "Kooperation", "Werbung", "Produktplatzierung".
- Verwende eine If-/Switch-Logik für die Entscheidung.
- Verwende Gmail Reply für Sponsoring-Mails.
- Verwende Gmail Label/Important für normale Mails.
- Credentials dürfen nicht erfunden werden. Nutze Platzhalter oder vorhandene Credential-Referenzen, falls diese aus bestehenden Workflows eindeutig hervorgehen.
- Keine bestehenden Dateien löschen oder überschreiben, außer es gibt bereits exakt diese Testdatei.

Sicherheitsanforderung:

- Baue zusätzlich einen "Dry Run"-Schalter ein.
- Wenn Dry Run aktiv ist, soll keine echte Antwort gesendet werden, sondern nur geloggt werden, was passieren würde.
- Standardmäßig soll Dry Run aktiviert sein.

Zusätzliche Entscheidungslogik:

- Der Workflow soll Sponsoring-Mails nicht sofort ablehnen, wenn die Mail Wörter wie "budget", "paid", "long-term", "sponsored video" oder einen Betrag enthält.
- In diesem Fall soll die Mail stattdessen mit dem Label "Sponsoring prüfen" markiert werden.
- Nur offensichtliche Low-Quality-Sponsoring-Mails sollen automatisch abgelehnt werden.

Nach dem Speichern:

- Prüfe, ob die JSON-Datei valide ist.
- Gib mir eine kurze Zusammenfassung:
  1. Wo wurde der Workflow gespeichert?
  2. Welche Nodes wurden verwendet?
  3. Wie wird Sponsoring erkannt?
  4. Wie kann ich Dry Run deaktivieren?
  5. Welche Credentials muss ich in n8n noch verbinden?
```
