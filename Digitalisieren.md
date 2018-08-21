# Digitalisieren von Objekten

Das Plugin stellt keine Werkzeuge zum Digitalisieren bereit, benutzen Sie dafür bitte die Bordmittel von QGIS. Wenn Sie neue Objekte digitalisieren, müssen Sie diese zunächst speichern, bevor Sie alle Attribute [[bearbeiten|Sachdaten]] können. Öffnet sich nach dem Digitalisieren die Standardeingabemaske von QGIS, können Sie selbstverständlich alle darin enthaltenen Attribute direkt eingeben. Möchten Sie ausschließlich die Maske des Plugins benutzen, empfiehlt es sich, die QGIS-Eingabemaske zu unterdrücken (Menü _Einstellungen_ - _Optionen_ - _Digitalisierung_). Die Maske des Plugins lässt sich über den Button _Objektaktion ausführen: XP_Sachdaten_ öffnen, siehe [[Bearbeiten von Sachdaten|Sachdaten]].

In den Basisobjekten jedes Fachschemas gibt es zur Unterstützung bei der Digitalisierung stets eine Objektart, die alle im Fachschema bisher enthaltenen Flächen bzw. Linien oder Punkte enthält (z.B. _BP_Basisobjekte.BP_Flaechenobjekte_). Darin ist für jedes Objekt seine Objektart und seine Objektartengruppe (= Modellbereich) eingetragen. 
Sie können mittels eines QGIS-Filters z.B. nur Objekte bestimmter Objektarten oder nur Flächenschlussobjekte anzeigen.

Achten Sie, insbesondere bei Flächenschlussobjekten auf topologisch sauberes Arbeiten.

## In Bereiche digitalisieren
Neu digitalisierte Objekte können automatisch einem oder mehreren Bereichen zugewiesen werden. Dafür müssen Sie diese Bereiche als [[aktive Bereiche|Bereiche]] festlegen.