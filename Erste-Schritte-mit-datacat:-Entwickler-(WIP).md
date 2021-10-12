## Katalogbearbeitung per GraphiQL Interface

### Abfragen

**Abfrage von Klassen** (XtdSubject)

````
{
    findSubjects(input: {query: "Beleuchtung"}) {
        nodes {
            id
            createdBy
        }
    }
}
````

**Abfrage von Größen** (XtdMeasures)

Wenn query kein Wert übergeben wird, werden alle Elemente der entsprechenden Abfrage wiedergegeben. 

````
{
    findMeasures(input: {query: ""}) {
        nodes {
            id
            versionId
        }
    }
}
````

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

Weitere GraphiQL-Befehle befinden sich innerhalb der "Docs" welche rechts oberhalb des Ausgabefensters des GraphiQL Interfaces zu finden sind!

***

### Einfügen

**Erstellen einer neuen Klasse** (XtdSubject)

````
mutation {
  createCatalogEntry(input: {
    catalogEntryType: ExternalDocument
    properties: {
      id: 1234
      version: {
        versionId: "1.0" 
        versionDate: "12.10.2021"
      }
      names: {
        id: 123
        languageTag: 1
        value: "Neue Klasse"
      }
    }
    tags: 234763214
  }) {
    catalogEntry{__typename}
  }
}
````

Weitere GraphiQL-Befehle befinden sich innerhalb der "Docs" welche rechts oberhalb des Ausgabefensters des GraphiQL Interfaces zu finden sind!

***

### Änderungen

**Aktualisieren eines Namens**
````
mutation {
  updateName(input: {
    catalogEntryId: 67574
    name: {
      translationId: 123
      value: "Neuer Name"
    }
  }) {
    catalogEntry{__typename}
  }
}
````

Weitere GraphiQL-Befehle befinden sich innerhalb der "Docs" welche rechts oberhalb des Ausgabefensters des GraphiQL Interfaces zu finden sind!

## Weiterentwicklung
Dieser Teil bezieht sich auf die Arbeit mit einer lokalen datacat-Instanz zur Entwicklung. Voraussetzung ist das erfolgreiche Durchführen des [Leitfaden zur lokalen Installation der datacat API und des datacat editors für die Entwicklung unter Windows](https://github.com/dd-bim/datacat/wiki/Leitfaden-zur-lokalen-Installation-der-datacat-API-und-des-datacat-editors-f%C3%BCr-die-Entwicklung-unter-Windows).

### Frontend

### Backend
Über das Docker-Interface besteht die Möglichkeit, die entsprechenden Dateien in Visual Studio Code (VSC) zu öffnen. Dort können Anpassungen vorgenommen werden. Um diese über den Editor sichtbar zu machen, muss zunächst der aktuelle Docker-Container heruntergefahren werden:

``$ docker compose down``

Anschließend kann der Container mit den Änderungen wieder neu gestartet werden:

``$ docker-compose up -d``
