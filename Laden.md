# Laden von Objektarten und Bereichen

## Definition Objektart
Objektarten sind die Strukturen, in die XPlanungsobjekte abgespeichert werden. Ein Objekt in diesem Sinne ist eine Geometrie (Punkt, Linie oder Polygon) mit ihren jeweiligen Sachattributen. Welche Attribute das sind, entscheidet die Objektart. Eine Grünfläche z.B. hat andere Attribute als eine Wohnbaufläche. Eine Objektart entspricht damit einem Layer in QGIS.

Übersichten der Kernobjektarten sind [hier](http://www.xplanungwiki.de/index.php?title=Spezifikationen) verlinkt (folgen Sie dem Link je nach der eingesetzten Version von XPlanung).

## Laden von Objektarten
Zum Laden von Objektarten (Layern) stellt das Plugin im Menü _Vektor_ Untermenüs für jede Planart (BP, FP, LP, RP und SO) zur Verfügung, deren jeweils erster (und meist auch einziger) Menüpunkt _Objektart laden_ ist. **Objektarten dürfen ausschließlich über diese Untermenüs im Menü _Vektor_ geladen werden!** Das Laden über die QGIS-eigenen Funktionen führt zu Programmfehlern.

Im _Objektart laden_-Dialog sehen Sie zunächst eine Liste der Modellbereiche. Ist die Liste leer wurde das entsprechende Fachschema nicht in die Datenbank geladen. Ein Klick auf das _Plus_ öffnet den Modellbereich und zeigt die enthaltenen Objektarten an. Sie können mit _Strg_ mehrere Objektarten auch aus mehreren Modellbereichen auswählen und gleichzeitig laden. Jeder Layer wird in eine Gruppe geladen, die mit dem Namen des jeweiligen Modellbereichs versehen ist; sie lassen sich damit leichter auffinden.

### Darstellungsvariante
Wenn Sie den Haken bei _Darstellungsvariante zusätzlich laden_ belassen, werden pro Objektart **zwei** Layer geladen, nämlich einmal _Objektart (editierbar)_ und zum zweiten _Objektart (Darst.)_. Die Darstellungsvariante enthält nur die für eine Darstellung nach PlanZV nötigen Attribute und ist, falls für die Darstellung nötig, ein Datenbankview mit dem Namen _Objektart_qv_ (_qv_ = QGIS-View). Beim Laden werden Sie für jede Darstellungsvariante jeder Objektart nach dem dafür gewünschten Stil gefragt; _XP-Standard_ ist an die PlanZV angelehnt. Sie können für jede Objektart beliebig viele [[eigene Stile speichern|Stile]] und bekommen diese dann hier ebenfalls zur Auswahl angezeigt. Unabhängig davon, für welchen Stil Sie sich entscheiden, werden **alle** vorhandenen Stile für diese Objektart nach QGIS geladen und können dann in QGIS gewechselt werden (Layerkontextmenü - _Stile_ - gewünschten Stil auswählen).

### editierbare Variante
Die editierbare Variante einer Objektart ist, wie der Name schon sagt, editierbar, d.h. sie enthält in der Datenmaske eines Objekts **alle** seine Attribute. Sie können über die Layeraktion _XP_Sachdaten_ diese Attribute einsehen und, sofern Sie Schreibrechte haben, auch [[editieren|Sachdaten]]. Weiters können Sie die Geometrie eines vorhandenen Objektes mithilfe der Bordmittel von QGIS ändern oder aber neue Objekte [[hinzudigitalisieren|Digitalisieren]].

## Bereich laden

### Definition Bereich
Ein _Bereich_ ist ein mindestens räumlich, teilweise aber zusätzlich inhaltlich abgegrenzter Teil eines Plans, z.B. eine Entwicklungskarte oder ein Detailplan.

### Laden von Bereichen
Sie laden einen Bereich über das Menü _Vektor_, Untermenü _XP_Bereich_ - _Bereich laden_. Im folgenden Dialog _Bereichsauswahl_ sehen Sie alle in einem Fachschema enthaltenen Pläne, durch Klick auf das _Plus_ sehen Sie die im jeweiligen Plan enthaltenen Bereiche, von denen Sie **einen** auswählen und laden können. Es werden jeweils nur die Pläne **eines** Fachschemas angezeigt; welches das sein soll, stellen Sie in _Bereichsauswahl beschränken auf_ ein. Dort werden Ihnen selbstverständlich nur die in die Datenbank geladenen Fachschemas zur Auswahl angeboten.

Einen Bereich laden bedeutet, alle Objektarten, die Objekte [[in diesem Bereich haben|Bereiche]], auschliesslich mit diesen Objekten als Darstellungslayer nach QGIS zu laden. Wenn Sie einen Bereich laden, laden Sie also eine "Karte". Haben Sie für eine Objektart für **diesen** Bereich einen [[eigenen Stil definiert|Stile]], wird er direkt angewendet, ansonsten, falls vorhanden, der Stil nach PlanZV. Alle zum Bereich gehörenden Layer werden in eine Gruppe mit dem Namen des Bereichs geladen, wobei zuunterst die Polygonlayer, darauf die Linienlayer und darauf die Punktlayer geladen werden. Evtl. müssen Sie für eine korrekte Darstellung die Layerreihenfolge ändern. Zusätzlich wird auch der Bereich selbst als Layer geladen.