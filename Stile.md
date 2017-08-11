# Speichern eigener Stile
Wie im Abschnitt über die [[Bereiche]] erläutert, können Sie für jede Objektart für jeden Bereich einen eigenen Darstellungsstil für QGIS festlegen. Sei es, dass Ihnen die Farbe des Standardstils nicht gefällt oder dass Sie weitere Unterteilungen benötigen. Sie können natürlich auch den Standardstil durch einen eigenen Stil ersetzen.

Voraussetzung für das Speichern eigener Stile sind Schreibrechte auf die Tabelle `QGIS.layer`.

## Erzeugen eines eigenen Stils
Üblicherweise sollten Sie, sofern vorhanden, mit dem Standardstil starten. [[Laden]] Sie also die Objektart, für die Sie einen eigenen Stil benötigen und laden Sie insbesondere die Darstellungsvariante, wählen Sie dafür den Stil _XP_Standard_. Nun bearbeiten Sie den Stil, die Beschriftung etc., bis Sie mit der Darstellung zufrieden sind.

## Speichern des eigenen Stils
Aktivieren Sie den Layer, dessen Stil Sie speichern möchten. Gehen Sie dann im Menü _Datenbank_ - _XPlanung_ auf _Layerstil speichern_. Sollte ein Stil bereits vorhanden sein (ist der Fall, falls _XP_Standard_ Ihre Basis war) werden Sie gefragt, ob Sie den vorhandenen Stil überschreiben wollen. Klicken Sie hier auf _Ja_, so wird der vorhandene Stil (im Beispiel _XP_Standard_) durch Ihren eigenen Stil ersetzt. Üblicherweise werden Sie jedoch auf _Nein_ klicken und kommen dann in eine Datenmaske. Im Feld _XP_Bereich_gid (name)_ vereinbaren Sie den Bereich, für den Ihr eigener Stil angewendet werden soll. Wenn Sie nun diesen Bereich [[laden|Laden]], wird die Objektart mit Ihrem Stil anstelle des Standardstils dargestellt.

## Löschen von Stilen
Über das Menü _Datenbank_ - _XPlanung_ - _gespeicherten Layerstil löschen_ können Sie den gerade aktiven Stil des aktiven Layers aus der Datenbank löschen. Sie aktivieren einen bestimmten Stil für einen Layer über das Layerkontextmenü - _Stile_ - gewünschten Stil auswählen. Der Name eines Stils in der Stilauswahl entspricht dem Name des Bereichs, für den der Stil abgespeichert wurde.
