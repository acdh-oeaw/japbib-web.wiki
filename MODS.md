 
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