# Arbeiten mit Bereichen

## Zusammenhang zwischen Bereich und Plan
Ein _Bereich_ ist ein mindestens räumlich (teilweise aber zusätzlich inhaltlich) abgegrenzter Teil eines Plans, z.B. eine Entwicklungskarte oder ein Detailplan, vereinfacht gesagt eine Zusammenstellung von Planinhalten in einer "Karte". Ein Plan wiederum besteht stets aus einem oder mehreren solcher Bereiche.
In der Praxis sollten Sie also als erstes ein Planobjekt anlegen (z.B. BP_Plan "Wohnen am Wasser") und dann Bereiche dafür (z.B: "Geltungsbereich 1", "Geltungsbereich 2").

Wird ein Objekt einem Bereich zugewiesen, wird es Teil dieser "Karte" und damit beim [[Laden des Bereichs|Laden]] in QGIS dargestellt. Da eine XPlanGML-Datei stets einen Plan mit seinen Bereichen und den darin enthaltenen Objekten beinhaltet, sind Objekte, die in keinem Bereich enthalten sind, gewissermaßen sinnlos.

[Neu in XPlan 5.0] Ein Objekt kann Inhalt eines jeden Bereichs egal, welchem Fachschema die beiden entstammen. Abweichend vom Standard kann ein Objekt gleichzeitig Inhalt mehrerer Bereiche sein.

## Aktive Bereiche festlegen und löschen
Das Plugin benutzt das Konzept der **aktiven Bereiche**. Das sind diejenigen Bereiche, denen Sie kollektiv Objekte zuweisen können. 

Beim ersten [[Laden|Laden]] einer Objektart nachdem Sie QGIS gestartet haben, werden Sie gefragt, ob Sie aktive Bereiche festlegen wollen. Klicken Sie auf _Nein_, haben Sie keine aktiven Bereiche. Klicken Sie auf _Ja_, kommen Sie in den Dialog _Bereichsauswahl_. Dort sehen Sie alle in einem Fachschema enthaltenen Pläne, durch Klick auf das _Plus_ sehen Sie die im jeweiligen Plan enthaltenen Bereiche; Sie können mehrere Bereiche auswählen und damit aktivieren aber immer nur Bereiche **eines** Fachschemas; welches das sein soll, stellen Sie in _Bereichsauswahl beschränken auf_ ein. Dort werden Ihnen selbstverständlich nur die in die Datenbank geladenen Fachschemas zur Auswahl angeboten, in denen es auch Pläne gibt. Bei weiteren Ladevorgängen werden Sie nicht mehr danach gefragt, ob Sie aktive Bereiche festlegen wollen.

### Bereichsmanager
Über das Menü _Vektor_ - _XP_Bereich_ - _Bereichsmanager starten_ öffnen Sie den Bereichsmanager. Darin können Sie
sehen, welche Bereiche aktiv sind und sie gegebenenfalls verändern. Benötigen Sie keine aktiven Bereiche mehr, wählen Sie _deaktivieren_. Weiterhin erlaubt der Bereichsmanager alle geladenen XPlan-Layer mit dem aktiven Bereich (oder den aktiven Bereichen) zu filtern. Es werden dann nur noch die Objekte in QGIS angezeigt, die dem aktiven Bereich (oder den aktiven Bereichen) zugewiesen sind.

## Objekte zu Bereichen zuweisen
### Kollektive Zuweisung
Sie können Objekte bereits beim [[Digitalisieren|Digitalisieren]] oder aber nachträglich einem Bereich zuweisen. Neu digitalisierte Objekte werden den aktiven Bereichen automatisch zugewiesen. 
Weiterhin können Sie über das Menü _Vektor_ - _XP_Bereich_ - _Auswahl den aktiven Bereichen zuordnen_ alle im aktiven Layer ausgewählten Objekte den aktiven Bereichen zuweisen.

### Individuelle Zuweisung
Beim [[Bearbeiten der Sachdaten|Sachdaten]] eines Objektes können Sie dieses Objekt jedem in der Datenbank enthaltenen Bereich. Diese Zuweisung ist unabhängig von den aktiven Bereichen immer möglich.

Auf dem selben Weg können Sie für einzelne Objekte die Zuweisung zu einzelnen Bereichen wieder aufheben.

