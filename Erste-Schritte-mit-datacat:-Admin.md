## Nutzerverwaltung

Über das Hamburger-Menu in der linken oberen Ecke kann auf das "**GraphiQL Interface**" zugegriffen werden. Über die Eingabeoberfläche auf der linken Seite können Anfragen an die GraphQL-Datenbank übermittelt werden. Im rechten Fenster wird die entsprechende Antwort der Datenbank angezeigt.

### Nutzer finden

Sofern der Nutzer mit dem angegebenen Usernamen existiert wird er mit seinem zugehörigen Parametern angezeigt. Wenn alle Nutzer ausgegeben werden sollen, muss dem "query"-Parameter ein leerer String übergeben werden.

```shell
{
    findAccounts(input: {query: "username"}) {
        nodes {
            username
            status
            created
            locked
            expired
            emailConfirmed
            credentialsExpired
        }
    }
}
```

### Nutzer-Rolle vergeben

Durch Setzen des Status auf "Verfified" wird dem Nutzer die Rolle "USER" zugewiesen.

```shell
mutation {
  updateAccountStatus(input: {
    username: "test"
    status: Verified
  }) {
    username
    status
  }
}
```
### Nutzer sperren

Durch eine Sperrung kann der Nutzer sich nicht mehr einloggen und nicht den Katalog bearbeiten.

```shell
mutation {
  lockAccount(username: "username") {
    username
    locked
  }
}
```

### Nutzer entsperren

```shell
mutation {
  unlockAccount(username: "username") {
    username
    locked
  }
}
```

### Nutzer löschen

Diese Aktion ist **nicht** rückgängig zu machen!

```shell
mutation {
  deleteAccount(username: "username") {
    username
  }
}
```

## Datenbank-Abfragen
Im Folgenden sind einige Beispiele abgebildet. Die vollständige Liste an Abfragen kann den "docs" (rechte obere Ecke) entnommen werden.
### Hierarchie
Gibt alle Elemente der Datenbank wieder. Filterung nach Element-Typ möglich.
```shell
{
    hierarchy(input: {rootNodeFilter: {idNotIn: ""}}) {
        nodes {
          	name
          	createdBy
          	created
           	lastModified
          	recordType
          	description
          	__typename
        }
    }
}
```

### Klassen-Abfrage
Abfrage einer Klasse über ID.
```shell
{
    findSubjects(input: {idIn: "14592ed2-2008-4eab-9dee-2c592cc72df0"}) {
        nodes {
          	id
          	name
          	createdBy
          	created
           	lastModified
          	recordType
          	description
          	__typename
        }
    }
}
```

### Prüfroutinen
Abfrage von fehlerhaften Katalogelementen. Prüfroutinen beginnen immer mit dem Präfix "find". Hier: Ausgabe aller Merkmale die weder einer Merkmalsgruppe oder einer Klasse zugeordnet sind.
```shell
{
  FindPropWithoutSubjectOrPropGroup(input: {rootNodeFilter: {}}) {
    nodes {
      __typename
      name
      description
      createdBy
      recordType
    }
  }
}
```