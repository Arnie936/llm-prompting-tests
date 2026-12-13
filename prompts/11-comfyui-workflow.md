# ComfyUI Workflow Test

```text
Du befindest dich in einem Ordner, der meine lokale ComfyUI-Installation enthält.

Aufgabe:
Erstelle einen neuen ComfyUI-Workflow, der ein lokal vorhandenes FLUX-Modell verwendet. Verwende bevorzugt ein kleines/schnelles FLUX-Modell, falls mehrere vorhanden sind, z. B. ein Modell mit Namen wie "flux", "schnell", "dev", "fp8", "gguf" oder ähnlich.

Wichtig:

- Untersuche zuerst die Ordnerstruktur.
- Finde heraus, wo Checkpoints, Modelle, VAE/Text-Encoder, ControlNets und Workflows gespeichert sind.
- Verwende keine externen Downloads.
- Verschiebe oder lösche keine bestehenden Dateien.
- Orientiere dich am Format vorhandener Workflow-Dateien, falls welche existieren.
- Erstelle einen einfachen, funktionierenden Text-to-Image-Workflow mit:
  - Prompt-Eingabe
  - FLUX-Modell
  - Sampler
  - Bildgenerierung
  - Save-Image-Node
- Falls ControlNet sinnvoll lokal verfügbar ist, füge optional eine deaktivierte ControlNet-Gruppe hinzu, aber der Workflow muss auch ohne ControlNet funktionieren.

Speichere den neuen Workflow dort, wo die anderen Workflows liegen, unter dem Namen:

"dein test.json"

Nach dem Speichern:

- Prüfe, ob die JSON-Datei gültig ist.
- Prüfe, ob alle referenzierten lokalen Modelldateien existieren.
- Gib mir eine kurze Zusammenfassung:
  1. Welches Modell wurde verwendet?
  2. Wo wurde der Workflow gespeichert?
  3. Welche Annahmen hast du getroffen?
  4. Gibt es Einschränkungen?
```
