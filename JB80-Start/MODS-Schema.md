# MODS Schema

Die bibliographischen Einträge der Japan-Bibliographie (JB 80) wurden nach MODS-Schema codiert.

 >  Metadata Object Description Schema (MODS) is a schema for a bibliographic element set that may be used for a variety of purposes, and particularly for library applications. The standard is maintained by the Network Development and MARC Standards Office of the Library of Congress with input from users. (http://www.loc.gov/standards/mods/)
 
* Siehe auch [MODS-Beispiele](MODS-Beispiele)

## Übersicht der wichtigsten MODS-Elemente  
 
Buch:
* `<genre>` =  Textsorte
* `<name>` = Autor
* `<titleInfo>`  = Titel
* `<originInfo>` = Ort, Verlag, Jahr
* `<subject>` = Schlagworte zu Form und Inhalt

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
* `<originInfo>` = hier nur Jahr 


## Details 

Folgende Details sind tlw. spezifisch für JB 80, wurden aber MODS-konform realisiert.

### *genre*, *relatedItem* und *subject*

Beispiel:
```xml
<genre authority="local">book</genre>
...
<relatedItem type="series">
      <titleInfo>...</titleInfo>
</relatedItem>
...
<subject>
      <topic>Einzelwerk</topic>
</subject>
```

*genre* enthält eine grobe Kategorisierung nach Textsorten, die durch Schlagworte (*subject/topic*) weiter verfeinert werden. *relatedItem* enthält Daten zu anderen Publikationen, die mit dem Eintrag in spezifischer Beziehung stehen. 
Die wichtigsten Textsorten mit den möglichen MODS-Elementen (genre, relatedItem) und Schlagworten (subject/topic) sind:

| genre                         | relatedItem[@type]                        | subject/topic             |
| ----------------------------- | ----------------------------------------- | ------------------------- |
| book                          | *series, *original, *otherVersion         | Einzelwerk                |
| book                          | *series, *original, *otherVersion         | Sammelwerk                |
| journal                       | *series, *otherVersion                    | Zeitschrift               |
| series                        | *otherVersion                             | Schriftenreihe            |
| series                        | *otherVersion                             | Zeitschriftenartige Reihe |
| bookSection                   | host, *original, *reviewOf, *otherVersion | Beitrag zu Sammelwerk     |
| journalArticle                | host, *original, *reviewOf, *otherVersion | Zeitschriftenartikel      |
| newspaperArticle              | host, *original, *reviewOf, *otherVersion | Zeitungsartikel           |
| newspaperArticle, bookSection | host, reviewOf, *otherVersion; *series    | Rezension                 |
| thesis                        | *original, *otherVersion                  | Habilitationsschrift      |
| thesis                        | *original, *otherVersion                  | Dissertation              |
| thesis                        | *original, *otherVersion                  | Magister-, Diplomarbeit   |

* `<relatedItem type="host">` ist bei unselbständigen Publikationen verpflichtend
* `<relatedItem type="reviewOf">` ist bei Rezensionen verpflichtend
* Alle anderen Typen sind optional (*)
* `<relatedItem type="otherVersion">` wurde kaum eingesetzt, da aus dem urspr. Code nicht maschinell generierbar, wird aber ggf. händisch ergänzt.

### roleTerm 

`<roleTerm>` ist ein Unterelement des `<name>` Tags und spezifiziert die Rolle einer Person im Hinblick auf die betreffende Publikation. 

```xml
<name type="personal">
   <namePart>Cieslick, Hubert</namePart>
   <role>
      <roleTerm type="code" authority="marcrelator">aut</roleTerm>
   </role>
</name>
```

Folgende role terms werden in diesem Projekt erkannt und interpretiert (JB 80 output): 

| MODS-Code | Bedeutung          | LIDOS (urspr. Code)          | JB 80 output |
| --------- | ------------------ | ---------------------------- | ------------ |
| aut       | author             | Autor, Verfasser, u.ä.       | [Autor]      |
| com       | compiler           | Auswahl, u.ä.                | Ausw.        |
| ctb       | contributor        | Mitarbeiter, Beitrag, u.ä.   | Mitarb.      |
| edt       | editor             | Herausgeber, u.ä.            | Hg.          |
| ill       | illustrator        | Ill.                         | Ill.         |
| pht       | photographer       | Fotos                        | Fotos        |
| red       | redactor           | Redaktion, Bearbeitung, u.ä. | Red.         |
| trl       | translator         | Übersetzer, u.ä.             | Übs.         |
| win       | wrote introduction | Einleitung, Nachwort, u.ä.   | Einl./Nachw. |
| hnr       | honoree            | [beteil. Pers., Festschrift] | Honoratior   |

* In den meisten  Zweifelsfällen — z.B. bei Interviewpartnern, beteiligten Musikern (CD), etc. — wurde „Mitarbeiter“ („ctb“) gewählt.

### dateIssued

Das Publikationsdatum steht in `<dateIssued>`, welches ein Unterelement von `<originInfo>` darstellt. Dazu gibt es in JB 80 folgende Besonderheiten:

* Jeder Eintrag sollte eine und nur eine Datumsangabe mit dem Attribut `keyDate="yes"` besitzen. Anhand dieses Attributs wird der Eintrag zeitlich sortiert. Falls mehrere *dateIssued*-Angaben vorhanden sind, sollten diejenigen, welche beim Datieren nicht berücksichtigt werden dürfen, den Attribut-Wert `keyDate="no"` erhalten. 
* Bei Büchern mit einer Angabe start–end wird das *spätere* Jahr als *keyDate="yes"* bezeichnet.
* Bei '''Serien''' ist das  '''Anfangsjahr''' als  *keyDate="yes"* zu bezeichnen.
* Datumsangaben mit Monat und Jahr werden nach dem Schema `encoding="w3cdtf"`(yyyy-mm-dd) codiert.
* Bei unklaren Datumsangaben wird das Attribut `qualifier="questionable"` angewendet.
* Zusätzliche Angaben zum Datum werden im Tag `<edition>` notiert.

#### Beispiele

1985–1986

```xml
<dateIssued point="start" keyDate="no">1985</dateIssued>
<dateIssued point="end" keyDate="yes">1986</dateIssued>
```

1985–
```xml
<dateIssued point="start" keyDate="yes">1985</dateIssued>`
```
 
16.6.1989, 1989/6, ...
```xml
<dateIssued keyDate="no" encoding="w3cdtf">1989-06-16</dateIssued>
<dateIssued  keyDate="no" encoding="w3cdtf">1989-06</dateIssued>
```

1994?, ? , im Druck
```xml
<dateIssued qualifier="questionable">1994</dateIssued> 

<dateIssued qualifier="questionable" /> 

<dateIssued qualifier="questionable" />
<edition>im Druck</edition>
```