
Damit die beiden Komponenten gegenseitig getestet und gemeinsam weiterentwickelt werden können, lassen sie sich miteinander verbinden. Die folgenden Hinweise helfen bei der Verknüpfung währen der Entwicklung. 

empfohlene IDE: Visual Studio Code (VSC)  
- benötigte Extensions: 
  - Docker
  - Java Extension Pack
  - JavaScript and TypeScript Nightly
  - Lombok Annotations Support for VS Code

für die Entwicklung installiert werden muss ebenfalls:
- [Docker for Windows](https://www.docker.com/products/docker-desktop)
- [JDK 15 / 15.0.1 / 15.0.2](https://jdk.java.net/archive/)
- [Node.js](https://nodejs.org/en/)
- [Maven](https://maven.apache.org/download.cgi)  


## datacat API: 
1. Klonen des Projektes [datacat](https://github.com/dd-bim/datacat) in einen lokalen Ordner
2. Abhängigkeiten installieren
```shell
$ mvn clean install
```
3. bei Bedarf Projekt neu starten (`Strg`+ `Shift` + `P`: _Java: Clean Java Language Server Workspace_)
4. Docker Images und Container erstellen
```shell
$ docker-compose up -d
```

**mögliche Probleme beim Einrichten des Projektes:**
- mvn not found -> Maven nicht installiert
- Download der Images schlägt fehl -> eventuell Proxy in Docker konfigurieren (siehe [Docker Docs](https://docs.docker.com/network/proxy/#configure-the-docker-client))


## datacat editor
1. Klonen des Projektes [datacat-editor](https://github.com/dd-bim/datacat-editor) in einen lokalen Ordner
2. Abhängigkeiten installieren
```shell
$ npm install
```
3. package.json muss geändert werden:
   - im abschnitt scripts müssen `start`, `build` und `test` wie folgt geändert werden:
```shell
"scripts": {
    "start": "REACT_APP_VERSION=$npm_package_version react-scripts start",
    "build": "REACT_APP_VERSION=$npm_package_version react-scripts build",
    "test": "REACT_APP_VERSION=$npm_package_version react-scripts test",
```
zu
```shell
"scripts": {
    "start": "react-scripts start --REACT_APP_VERSION=$npm_package_version",
    "build": "react-scripts build --REACT_APP_VERSION=$npm_package_version",
    "test": "react-scripts test --REACT_APP_VERSION=$npm_package_version",
```
4. in der .env-Datei wird die Variable `REACT_APP_API=http://localhost:8080/graphql` hinzugefügt, welche die Verbindung zur API über den Port 8080 regelt
5. starten des Editors
```shell
$ npm start
```
  
Der Login ist durch die Verbindung zur API nun funktionstüchtig, sodass man auf alle Seiten des Editors gelangt (Logindaten siehe `docker-compose.yml` der API). Der Editor kann nun währen der Laufzeit verändert werden. Durch Speichern der Änderungen wird der Editor im Browser aktualisiert

**mögliche Probleme beim Einrichten des Projektes:**
- npm not found -> Node.js nicht installiert
- Firefox zeigt manchmal nicht alle Elemente der Oberfläche an -> Empfehlung: Chrome oder Edge für die Entwicklung benutzen