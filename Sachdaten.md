# Bearbeiten von Sachdaten

Sachdaten (Attributwerte) von Objekten bearbeiten Sie in einer Datenmaske, die über das Plugin _DataDrivenInputMask_ (siehe [[Voraussetzungen|Voraussetzungen]]) erzeugt wird. Die Datenmaske hat stets mehrere Reiter, die der Objektartenhierarchie der Objektart entspricht, der das Objekt entstammt. Der Reiter der konkreten Objektart (z.B. _FP_BebauungsFlaeche_) steht dabei ganz links, der Reiter der obersten Objektart (z.B. _XP_Objekt_) ganz rechts. 

Sie können die Datenmaske öffnen, indem Sie in einem beliebigen _(editierbar)_-[[Layer|Laden]] die Objektaktion _XP_Sachdaten_ anwählen und damit auf ein Objekt in der Karte klicken. Werden beim Klick mehrere Objekte getroffen, öffnen sich ihre Masken nacheinander. Über die Suchfunktion des Plugins _DataDrivenInputMask_ im Menü _Vektor_ - _Datengetriebene Eingabemaske_ - _Suchmaske anzeigen_ können Sie konkrete Objekte nach logischen Kriterien suchen. Wird ein Objekt gefunden, wird seine Dateneingabemaske direkt angezeigt, bei mehreren Treffern wieder nacheinander.

**Sobald Sie Objektdaten ändern und auf _Ok_ klicken, werden die Änderungen sofort übernommen; die QGIS-Undo-Funktion ist hier wirkungslos!**

## Eingabemaske beim Digitalisieren
Praktisch wäre es, wenn sich die Eingabemaske direkt öffnete, nachdem ein Objekt neu [[digitalisiert|Digitalisieren]] wurde. Dies ist leider aus technischen Gründen derzeit nicht möglich, weil zu dem Zeitpunkt, in dem ein Objekt digitalisiert wurde, das Objekt nur in QGIS existiert; es können deshalb keine Referenzen darauf in der Datenbank angelegt werden.