# MODS Beispiele

# Buch

> Cieslick, Hubert/ Koch, Alois (Hg., Übs.), *Das Blut der Märtyrer ist Samen der Christen. Bilder aus der japanischen Kirchengeschichte.*
> Bergisch Gladbach: Heider, 1988 (100 S., Ill.)

```xml
...
   <genre authority="local">book</genre>
   <name type="personal">
      <namePart>Cieslick, Hubert</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
      </role>
   </name>
   <name type="personal">
      <namePart>Koch, Alois</namePart>
      <role>
          <roleTerm type="code" authority="marcrelator">edt</roleTerm>
          <roleTerm type="code" authority="marcrelator">trl</roleTerm>
      </role>
   </name>
   <titleInfo>
      <nonSort>Das</nonSort>
      <title>Blut der Märtyrer ist Samen der Christen</title>
      <subTitle>Bilder aus der japanischen Kirchengeschichte</subTitle>
   </titleInfo>
   <originInfo>
      <dateIssued keyDate="yes">1988</dateIssued>
      <publisher>Heider</publisher>
      <place>
         <placeTerm type="text">Bergisch Gladbach</placeTerm>
      </place>
   </originInfo>
   <physicalDescription>
      <extent unit="page">100</extent>
      <note>Ill.</note>
   </physicalDescription>  
   <subject>
      <topic>Einzelwerk</topic>
   </subject>
 ...
```

## Zeitschrift 
 
> *Japan aktuell. Zeitschrift für Politik, Wirtschaft und Kultur.* Bonn: Derpa, 1984–1997. (Ersch. zweimonatlich.)
 
```xml
...
   <genre authority="local">journal</genre>
   <titleInfo>
      <title>Japan aktuell</title>
      <subTitle>Zeitschrift für Politik, Wirtschaft und Kultur</subTitle>
   </titleInfo>
   <originInfo>
      <dateIssued keyDate="yes" point="start">1984</dateIssued>
      <dateIssued keyDate="no" point="end">1997</dateIssued>
      <publisher>Derpa</publisher>
      <place>
         <placeTerm type="text">Bonn</placeTerm>
      </place>
      <issuance>serial</issuance>
   </originInfo>
   <note type="footnotes">Ersch. zweimonatlich</note> 
   <subject usage="primary">
      <topic>Zeitschrift</topic>
   </subject>
 ...
```

### Zeitschriftenartikel

> Abe, Kôbô/ Arimura, T. (Übs.), „Der rote Kokon.“ *Mu-u-ze* 5 (1986), S. 65–69 (orig. *Akai mayu*, 1950) 

```xml
...
   <genre authority="local">journalArticle</genre>
   <name type="personal">
      <namePart>Abe, Kôbô</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
      </role>
   </name>
   <name type="personal">
      <namePart>Arimura, T.</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">trl</roleTerm>
      </role>
   </name>
   <titleInfo>
      <nonSort>Der</nonSort>
      <title>rote Kokon</title>
   </titleInfo>
   <relatedItem type="host">
      <titleInfo>
         <title>Mu-u-ze</title>
      </titleInfo>
      <originInfo>
         <dateIssued keyDate="yes">1986</dateIssued>
      </originInfo>
      <part>
         <extent unit="page">
            <start>65</start>
            <end>69</end>
         </extent>
         <detail type="issue">
            <number>5</number>
         </detail>
      </part>
   </relatedItem>
   <relatedItem type="original">
      <titleInfo>
         <title>Akai mayu</title>
      </titleInfo>
      <originInfo>
         <dateIssued keyDate="no">1950</dateIssued>
      </originInfo>
   </relatedItem>
   <subject>
      <topic>Zeitschriftenartikel</topic>
   </subject>
   ...
```

### Beitrag in Sammelband

> Schauwecker, Detlev, „Terakoya no dan oder Die Dorfschule. Bemerkungen zu fünf Bearbeitungen eines japanischen Bühnenstoffs.“ In: Lokowandt, Ernst (Hg.), ''Referate des 1. Japanologentags der OAG in Tokyo.'' München: Iudicium-Verl., 1990, S. 207–208 

```xml
...
   <genre authority="local">bookSection</genre>
   <name type="personal">
      <namePart>Schauwecker, Detlev</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
      </role>
   </name>
   <titleInfo>
      <title>Terakoya no dan oder Die Dorfschule</title>
      <subTitle>Bemerkungen zu fünf Bearbeitungen eines japanischen Bühnenstoffs</subTitle>
   </titleInfo>
   <relatedItem type="host">
      <titleInfo>
         <title>Referate des 1. Japanologentags der OAG in Tokyo</title>
      </titleInfo>
      <name type="personal">
         <namePart>Lokowandt, Ernst</namePart>
         <role>
            <roleTerm type="code" authority="marcrelator">edt</roleTerm>
         </role>
      </name>
      <originInfo>
         <dateIssued keyDate="yes">1990</dateIssued>
         <publisher>Iudicium-Verl.</publisher>
         <place>
            <placeTerm type="text">München</placeTerm>
         </place>
      </originInfo>
      <part>
         <extent unit="page">
            <start>207</start>
            <end>208</end>
         </extent>
      </part>
   </relatedItem>
   <subject>
      <topic>Beitrag zu Sammelwerk</topic>
   </subject>
   ...
```

### Diplomarbeit, Diss, etc.

Für Arbeiten, die als Hochschulschriften gekennzeichnet sind:

```xml
...
  <genre authority="local">thesis</genre>
   <name type="personal">
      <namePart>Bachmayer, Eva</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
      </role>
   </name>
   <titleInfo>
      <nonSort>"</nonSort>
      <title>Gequälter Engel"</title>
      <subTitle>Das Frauenbild in den erotischen Comics in Japan</subTitle>
   </titleInfo>
   <originInfo>
      <place>
         <placeTerm type="text">Wien</placeTerm>
      </place>
      <publisher>Univ. Wien</publisher>
      <dateIssued keyDate="yes">1985</dateIssued>
   </originInfo>
   <physicalDescription>
      <extent unit="page">149</extent>
      <note>Ill.</note>
   </physicalDescription>
   <subject>
      <topic>Magister-, Diplomarbeit</topic>
   </subject>
   ...
```

* `<genre authority="local">thesis</genre>` für alle;
* Form des Diploms mit `<subject><topic>` unterscheiden:

```xml
<topic>Magister-, Diplomarbeit</topic>
<topic>Dissertation</topic>
<topic>Habilitationsschrift</topic> 
```

NB: Kommerzielle Publikationen, die aus Hochschulschriften hervorgegangen sind, haben (im Ggs. zum urspr. LIDOS-Code) kein `<genre>thesis</genre>` und auch kein subject „Magisterarbeit“, da es ja bereits einen Eintrag zur unveröffentlichten Arbeit geben sollte. (Werden beide gezählt, würde das die Zahl der Hochschulschriften verfälschen!). 

**Ausnahme**: Wenn ansonsten kein Eintrag mit der entsprechenden Hochschulschrift in JB80 vorhanden ist, werden derartige Publikationen mit zwei genres versehen werden, nämlich „thesis“ und z.B. „book“. Auch das entsprechende subject sollte beibehalten. (Auf diese Weise ist gewährleistet, dass der Eintrag auch unter Diss etc. aufscheint.)

### Rezension¶

```xml
...
   <typeOfResource>text</typeOfResource>
   <genre authority="local">journalArticle</genre>
   <name type="personal">
      <namePart>Kaneko, Martin</namePart>
      <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
      </role>
   </name>
   <titleInfo>
      <title>Rezension zu: Tätowierung ostasiatischer Art (Martischnig, Michael; 1987)</title>
   </titleInfo>
   <nowiki><!-- Rezensiertes Werk: --></nowiki>
   <relatedItem type="reviewOf">
     <titleInfo>
        <title>Tätowierung ostasiatischer Art</title>
     </titleInfo>
     <name type="personal">
       <namePart>Martischnig, Michael </namePart>
       <role>
         <roleTerm type="code" authority="marcrelator">aut</roleTerm>
       </role>
     </name>
     <originInfo>
        <dateIssued keyDate="no">1987</dateIssued>
     <publisher>Verl. der Österr. Akad. der Wiss.</publisher>
     <place>
        <placeTerm type="text">Wien</placeTerm>
     </place>
     </originInfo>
   </relatedItem> 
   <nowiki><!-- erschienen in: --></nowiki>
   <relatedItem type="host">
      <titleInfo>
         <title>Informationen des Akademischen Arbeitskreises Japan</title>
      </titleInfo>
      <originInfo>
         <dateIssued keyDate="yes">1989</dateIssued>
      </originInfo>
      <part>
         <extent unit="page">
            <start>4</start>
            <end>7</end>
         </extent>
         <detail type="issue">
            <number>2</number>
         </detail>
      </part>
   </relatedItem>
   <subject usage="primary">
      <topic>Rezension</topic>
   </subject>
   <subject usage="secondary">
      <topic>Form</topic>
   </subject>
   ...
```

* Bei mehreren rezensierten Werken erhält jedes rezensierte Werk ein eigenes *relatedItem/@reviewOf*. 
* Ist ein rezensiertes Werk ein nicht-selbständiger Teil eines übergeordneten Werkes, stehen die Angaben des übergeordneten Werkes als ein eigenes *relatedItem/@host* innerhalb von *relatedItem/@reviewOf*.
