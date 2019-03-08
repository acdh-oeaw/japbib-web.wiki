 
## Übersicht der wichtigsten MODS-Elemente 

Siehe auch [MODS-Beispiele](MODS-Beispiele)

### Was ein typischer Eintrag enthalten sollte
 
Buch:
* `<genre>` =  Textsorte
* `<name>` = Autor
* `<titleInfo>`  = Titel
* `<originInfo>` = Ort, Verlag, Jahr
* `<subject>` = Angabe zum Inhalt

Artikel in Buch, Zeitschrift oder Zeitung: 
* `<genre>`
* `<name>`
* `<titleInfo>`
* `<relatedItem type="host">` = Werk, aus dem der Artikel stammt 
* `<subject>`

Buch in  *relatedItem/@host*:
* `<name>`
* `<titleInfo>` 
* `<originInfo>`
* `<part>` = Seitenzahlen des betreffenden Kapitels

Zeitschrift in *relatedItem/@host*:   
* `<titleInfo>`
* `<part>` = Angaben zur Zeitschriftennummer und Seitenzahlen des betreffenden Artikels
* `<originInfo>` = Jahr 


### Details zu *genre*, *relatedItem* und *subject*

*genre* enthält eine grobe Kategorisierung nach Textsorten, die durch Schlagworte (*subject/topic*) weiter verfeinert werden. *relatedItem* enthält Daten zu anderen Publikationen, die mit dem Eintrag in spezifischer Beziehung stehen. 
Die wichtigsten Textsorten mit den möglichen MODS-Elementen (genre, relatedItem) und Schlagworten (subject/topic) sind:

|  genre | relatedItem[@type] | subject/topic |
| ------ | ------ | ------ |
| book | *series, *original, *otherVersion | Einzelwerk | 
| book | *series, *original, *otherVersion | Sammelwerk|
| journal | *series, *otherVersion | Zeitschrift|
| series | *otherVersion | Schriftenreihe |
| series| *otherVersion | Zeitschriftenartige Reihe|
| bookSection | host, *original, *reviewOf, *otherVersion| Beitrag zu Sammelwerk|
| journalArticle | host, *original, *reviewOf, *otherVersion | Zeitschriftenartikel|
| newspaperArticle | host, *original, *reviewOf, *otherVersion| Zeitungsartikel|
| newspaperArticle, bookSection | host, reviewOf, *otherVersion; *series |Rezension|
| thesis | *original, *otherVersion | Habilitationsschrift|
| thesis | *original, *otherVersion | Dissertation|
| thesis | *original, *otherVersion | Magister-, Diplomarbeit| 


* `<relatedItem type="host">` ist bei unselbständigen Publikationen verpflichtend, alle anderen Typen sind optional (*)
* `<relatedItem type="otherVersion">` wurde kaum eingesetzt, wäre aber ggf. händisch zu ergänzen.
