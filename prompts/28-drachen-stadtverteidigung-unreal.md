# Drachen-Stadtverteidigung in der Unreal Engine

Voraussetzung: Unreal Engine 5 und ein Agent, der die Engine steuern kann, zum Beispiel über einen Unreal-MCP-Server, Python im Editor oder die Kommandozeile. Vor dem Abschicken den Abschnitt „3D-Modelle“ am Ende des Prompts ausfüllen. Bleibt er leer, wählt das Modell die Quellen selbst.

```text
Erstelle ein spielbares 3D-Actionspiel in der Unreal Engine. Ich spiele einen blauen Drachen und verteidige eine Stadt gegen angreifende rote Drachen. Woher die Modelle für die Drachen, Gebäude und Requisiten kommen, steht unten im Abschnitt „3D-Modelle“. Fehlen meinem Drachen ein Rig oder Animationen, die er für das Spiel braucht, ergänze sie, ohne sein Aussehen zu verändern.

Ich steuere den blauen Drachen in der Third-Person-Perspektive. Ich möchte über die Dächer fliegen, zwischen Türmen hindurchmanövrieren, steigen, sinken und den Feuerstößen der roten Drachen ausweichen können. Die Kamera folgt mir so, dass ich beim Fliegen die Stadt überblicke und beim Zielen sehe, wo mein Wasserstrahl trifft. Zeige mir zum Spielstart kurz die Steuerung.

Mein blauer Drache spuckt Wasser. Mit dem Wasserstrahl kann ich rote Drachen treffen und Brände in der Stadt löschen. Der Strahl kommt sichtbar aus dem Maul und folgt meiner Zielrichtung. Wenn ich einen gegnerischen Drachen treffe, reagiert er auf den Treffer. Wenn ich auf ein brennendes Dach ziele, werden die Flammen kleiner und erlöschen, sobald ich genug Wasser darauf gerichtet habe.

Die roten Drachen greifen die Stadt aus verschiedenen Richtungen in mehreren Wellen an. Sie fliegen Gebäude an und setzen sie mit ihrem Feueratem in Brand. Wenn ich sie abfange, können sie sich gegen mich wenden. Kündige einen Feuerstoß durch eine erkennbare Animation an, damit ich reagieren und ausweichen kann.

Die Verteidigung der Stadt ist das eigentliche Spielziel. Brennende Gebäude erleiden mit der Zeit Schaden. Dadurch muss ich im Kampf entscheiden, ob ich einen angreifenden Drachen verfolge oder zuerst einen Brand lösche. Zeige meine Gesundheit, den Zustand der Stadt und die aktuelle Angriffswelle an. Ich gewinne, wenn ich alle roten Drachen besiege und die Stadt überlebt. Ich verliere, wenn mein Drache besiegt oder die Stadt zerstört wird. Danach kann ich die Partie neu starten.

Gestalte eine Stadt mit einem chinesischen Kaiserpalast im Zentrum, Türmen und breiten Plätzen. Die Gebäude sollen aus der Luft gut zu unterscheiden sein. Lass zwischen ihnen genug Raum für schnelle Flugmanöver und sorge dafür, dass ich Brände auch aus der Entfernung erkennen kann.

Setze die spielbare Szene in der Unreal Engine um. Finde selbst heraus, wie du die Engine auf diesem Rechner steuerst, und lege für das Spiel ein eigenes, neues Projekt an. Animiere Flügelschläge, Gleitflug, enge Kurven, Ausweichmanöver sowie Feuer- und Wasseratem. Die Drachen sollen sich beim Kurvenflug sichtbar in die Kurve legen. Wo Wasser auf Feuer trifft, soll Dampf aufsteigen. Nutze Bewegungsunschärfe bei schnellen Manövern so sparsam, dass Gegner und Ziele erkennbar bleiben. Orientiere dich bei Animationen, Beleuchtung und Effekten an der Qualität eines AAA-Spiels.

Teste anschließend eine vollständige Partie in der Unreal Engine. Prüfe dabei Flugsteuerung, Kamera, Treffer mit dem Wasserstrahl, das Entzünden und Löschen von Gebäuden sowie die Sieg- und Niederlagebedingungen. Behebe Fehler, die du beim Spielen feststellst.

Lass einen separaten Kritiker-Agenten die visuelle Qualität des laufenden Spiels anhand von Spielszenen auf einer Skala von 0 bis 10 bewerten. Kannst du keinen zweiten Agenten starten, bewerte in einem eigenen Durchgang nur anhand der Screenshots. Der Kritiker beurteilt, wie gut die Spielfigur zu ihrer Vorlage aus dem Abschnitt „3D-Modelle“ passt (ohne Vorlage: wie stimmig sie aussieht), dazu die Fluganimationen, die Stadt und das Zusammenspiel von Feuer und Wasser. Ziel sind mehr als 8,5 Punkte. Solange die Wertung bei 8,5 oder darunter liegt, überarbeite die konkret beanstandeten Punkte und lass das Ergebnis erneut bewerten. Beende die Schleife spätestens nach vier Bewertungsrunden und gib die tatsächlich erreichte Wertung an.

Nenne zum Schluss, wie ich das Spiel starte, und woher jedes verwendete Modell stammt.

## 3D-Modelle

[HIER EINTRAGEN, woher die Modelle kommen. Eine Zeile pro Asset genügt, zum Beispiel:
- Blauer Drache: modellierst du selbst in Blender und importierst ihn in Unreal.
- Blauer Drache: liegt als FBX/GLB unter <Pfad>, texturiert, noch ohne Skelett.
- Rote Drachen: generierst du mit <Tool oder MCP-Server, z. B. Tripo oder Meshy>.
- Stadt, Palast und Requisiten: baust du aus Unreal-Bordmitteln oder nimmst freie Assets von Fab.
- Referenzbilder der Drachen: liegen unter <Pfad>.
Steht hier nichts, entscheide selbst.]
```
