## Nutzerverwaltung

Über das Hamburger-Menu kann auf das "**GraphiQL Interface**" zugegriffen werden. In diesem können im linken Feld Anfragen an die GraphQL-Datenbank übermittelt werden. Im rechten Fenster wird die entsprechende Antwort der Datenbank angezeigt.

### Nutzer finden

Wenn der Nutzer mit dem angegebenen Usernamen existiert wird er mit seinem zugehörigen Status angezeigt.

``
{
    findAccounts(input: {query: "username"}) {
        nodes {
            username
            status
        }
    }
}
``

### Nutzer-Rolle vergeben

Durch Setzen des Status auf "Verfified" wird dem Nutzer die Rolle "USER" zugewiesen.

``
mutation {
  updateAccountStatus(input: {
    username: "test"
    status: Verified
  }) {
    username
    status
  }
}
``
### Nutzer sperren

Durch eine Sperrung kann der Nutzer sich nicht mehr einloggen und nicht den Katalog bearbeiten.

``mutation {
  lockAccount(username: "username") {
    username
    locked
  }
}``

### Nutzer entsperren

``mutation {
  unlockAccount(username: "username") {
    username
    locked
  }
}``

### Nutzer löschen

Diese Aktion ist **nicht** rückgängig zu machen!

``mutation {
  deleteAccount(username: "username") {
    username
  }
}``