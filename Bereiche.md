# Arbeiten mit Bereichen

## Zusammenhang zwischen Bereich und Plan
Ein _Bereich_ ist ein mindestens räumlich (teilweise aber zusätzlich inhaltlich) abgegrenzter Teil eines Plans, z.B. eine Entwicklungskarte oder ein Detailplan, vereinfacht gesagt eine Zusammenstellung von Planinhalten in einer "Karte". Ein Plan wiederum besteht stets aus einem oder mehreren solcher Bereiche.
In der Praxis sollten Sie also als erstes ein Planobjekt anlegen (z.B. BP_Plan "Wohnen am Wasser") und dann Bereiche dafür (z.B: "Geltungsbereich 1", "Geltungsbereich 2").

Wird ein Objekt einem Bereich zugewiesen, wird es Teil dieser "Karte" und damit beim [[Laden des Bereichs|Laden]] in QGIS dargestellt. Da eine XPlanGML-Datei stets einen Plan mit seinen Bereichen und den darin enthaltenen Objekten beinhaltet, sind Objekte, die in keinem Bereich enthalten sind, gewissermaßen sinnlos.

Ein Objekt kann nur originärer Inhalt eines Bereichs sein, der dem selben Fachschema entstammt, wie seine Objektart, also z.B. können nur BP_*-Objekte originärer Inhalt eines konkreten BP_Bereichs sein. Sollen Objekte eines anderen Fachschemas in einem Bereich mit angezeigt werden, gibt es die Möglichkeit, sie _nachrichtlich_ zu _übernehmen_.

## Aktive Bereiche festlegen und löschen
Das Plugin benutzt das Konzept der **aktiven Bereiche**. Das sind diejenigen Bereiche, denen Sie kollektiv Objekte zuweisen können. 

Beim ersten [[Laden|Laden]] einer Objektart nachdem Sie QGIS gestartet haben, werden Sie gefragt, ob Sie aktive Bereiche festlegen wollen. Klicken Sie auf _Nein_, haben Sie keine aktiven Bereiche. Klicken Sie auf _Ja_, kommen Sie in den Dialog _Bereichsauswahl_. Dort sehen Sie alle in einem Fachschema enthaltenen Pläne, durch Klick auf das _Plus_ sehen Sie die im jeweiligen Plan enthaltenen Bereiche; Sie können mehrere Bereiche auswählen und damit aktivieren aber immer nur Bereiche **eines** Fachschemas; welches das sein soll, stellen Sie in _Bereichsauswahl beschränken auf_ ein. Dort werden Ihnen selbstverständlich nur die in die Datenbank geladenen Fachschemas zur Auswahl angeboten. Bei weiteren Ladevorgängen werden Sie nicht mehr danach gefragt, ob Sie aktive Bereiche festlegen wollen.
Sollte der ausgewählte Bereich aus einem anderen Fachschema stammen, als die zu ladende Objektart, erhalten Sie einen Hinweis und können Ihre Bereichsauswahl überarbeiten. Das gleiche passiert, wenn Sie bereits aktive Bereiche haben, aber eine Objektart aus einem anderen Fachschema laden.

Die aktiven Bereiche können über das Menü _Vektor_ - _XP_Bereich_ - _Aktive Bereiche festlegen_ zu jedem Zeitpunkt verändert werden. Benötigen Sie keine aktiven Bereiche mehr, wählen Sie im Menü _Vektor_ - _XP_Bereich_ - _Aktive Bereiche löschen_. Dieser Menüpunkt ist nur aktiv, wenn Sie aktuell aktive Bereiche vereinbart haben.

## Objekte zu Bereichen zuweisen
### Kollektive Zuweisung
Sie können Objekte bereits beim [[Digitalisieren|Digitalisieren]] oder aber nachträglich einem Bereich zuweisen. Neu digitalisierte Objekte werden den aktiven Bereichen automatisch zugewiesen. 
Weiterhin können Sie über das Menü _Vektor_ - _XP_Bereich_ - _Auswahl den aktiven Bereichen zuordnen_ alle im aktiven Layer ausgewählten Objekte den aktiven Bereichen zuweisen. Über _Auswahl nachrichtlich übernehmen_ weisen Sie die ausgewählten Objekte den aktiven Bereichen zur nachrichtlichen Übernahme zu, d.h. die Objekte sind dann kein originärer Inhalt des jeweiligen Bereichs bzw. Plans.

### Individuelle Zuweisung
Beim [[Bearbeiten der Sachdaten|Sachdaten]] eines Objektes können Sie dieses Objekt jedem in der Datenbank enthaltenen Bereich des selben Fachschemas zuweisen, auch nachrichtlich (dann auch Bereichen anderer Fachschemas). Diese Zuweisung ist unabhängig von den aktiven Bereichen immer möglich.

Auf dem selben Weg können Sie für einzelne Objekte die Zuweisung zu einzelnen Bereichen wieder aufheben.

