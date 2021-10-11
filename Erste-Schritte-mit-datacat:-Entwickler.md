## Katalogbearbeitung per GraphiQL Interface

### Abfragen
Bei Abfragen sind folgende Knoten (nodes) möglich:
* id
* name
* tags {}
* names {}
* groups {}
* created
* actsUpon {}
* composes {}
* createdBy
* versionId
* groupedBy {}
* recordType
* assignedTo {}
* associates {}
* composedBy {}
* __typename
* versionDate
* description
* actedUponBy {}
* collectedBy {}
* specializes {}
* lastModified
* assignedValues {} 
* assignedProperties {}
* assignedCollections {}
* assignedPropertiesWithValues {}

***


**Beispielabfragen**

Wenn query kein Wert übergeben wird, werden alle Elemente der entsprechenden Abfrage wiedergegeben (siehe "Abfrage von Größen"). 

Abfrage von Klassen (XtdSubject)

``{
    findSubjects(input: {query: "Beleuchtung"}) {
        nodes {
            id
            createdBy
        }
    }
}``

Abfrage von Größen (XtdMeasures)

``{
    findMeasures(input: {query: ""}) {
        nodes {
            id
            versionId
        }
    }
}``

Weitere Abfragen innerhalb der "Docs" welche über einen Button rechts oberhalb des Ausgabefensters des GraphiQL Interfaces!

### Änderungen

### Einfügen

## Weiterentwicklung
Dieser Teil bezieht sich auf die Arbeit mit einer lokalen datacat-Instanz zur Entwicklung. Voraussetzung ist das erfolgreiche Durchführen des [Leitfaden zur lokalen Installation der datacat API und des datacat editors für die Entwicklung unter Windows](https://github.com/dd-bim/datacat/wiki/Leitfaden-zur-lokalen-Installation-der-datacat-API-und-des-datacat-editors-f%C3%BCr-die-Entwicklung-unter-Windows).

### Frontend

### Backend