# Für Nutzer (ohne Entwicklungsumgebung)
Um die Funktionen von datacat lokal testen zu können, werden keine Programmierkenntnisse benötigt. Wenn eine Einsicht in den Quellcode gewünscht ist, bitte den zweiten Teil dieser Anleitung durchführen.

Für die Installation wird folgendes benötigt:
- [Docker for Windows](https://www.docker.com/products/docker-desktop)
- [git](https://git-scm.com/download/win)
- [JDK 15 / 15.0.1 / 15.0.2](https://jdk.java.net/archive/)

## Installation
Eingerahmte Befehle mit einem $ sind in der cmd auszuführen (Ausführung ohne das $)
1. Ordner anlegen in welchem datacat-Installationsdateien gespeichert werden sollen
2. Docker Desktop starten
3. cmd (Eingabeaufforderung) über Windows-Suchleiste öffnen
4. Zu erstelltem Ordner navigieren:
```shell
$ cd Pfad/zu/Ordner
```
Wenn Befehl nicht funktioniert: vorher einmal E: (Laufwerkbezeichnung, E als Beispiel) ausführen um zum gewünschten Laufwerk zu wechseln.

5. Klonen des Projektes (Befehl in cmd ausführen)
```shell
$ git clone https://github.com/dd-bim/datacat-stack.git
```
6. Navigation ins Unterverzeichnis
```shell
$ cd datacat-stack
```
7. Dateien umbenennen
```shell
$ ren env.example.txt .env
```
```shell
$ ren docker-compose.override.example.yml docker-compose.override.yml
```
8. Anpassen von docker-compose.override.yml

Rechtsklick auf Datei -> Öffnen Mit -> Editor -> in jeder dieser Zeilen das # am Anfang entfernen -> Speichern und Schließen
```shell
#  api:
#    environment:
#      - spring.mail.username=postmaster@my.domain
#      - spring.mail.password=mypassword
#      - spring.mail.properties.mail.smtp.auth=true
#      - spring.mail.properties.mail.smtp.connectiontimeout=5000
#      - spring.mail.properties.mail.smtp.timeout=5000
#      - spring.mail.properties.mail.smtp.writetimeout=5000
#      - spring.mail.properties.mail.smtp.starttls.enable=true
```
9. Aktuelle Dateien herunterladen
```shell
$ docker compose pull
```
10. Dateien in Docker laden
```shell
$ docker compose build
```
11. Datacat in Docker starten
```shell
$ docker compose up -d
```

Im Browser sollte nun über [localhost:3000](http://localhost:3000) die lokale datacat-Instanz aufrufbar sein (kann beim ersten mal Starten bis zu einer Minute dauern). Der Login erfolgt über den Benutzernamen 'admin' und das Passwort 'changeme'. Wenn gewünscht, kann das Passwort in der .env-Datei (in der ersten Zeile) angepasst werden.

Diese datacat-Instanz kann nur zum lokalen Testen der Katalog-Benutzung verwendet werden. Registrierung neuer Nutzer oder gleichzeitige Bearbeitung des Kataloges sind nicht verfügbar.

Zum Stoppen der Anwendung kann über die Docker Desktop Oberfläche im Reiter 'Container/Apps' der 'datacat-stack'-Container gestoppt werden und bei Bedarf wieder hochgefahren werden. Die erstellten Katalogelemente bleiben dabei erhalten.

***


# Für Entwickler (mit Entwicklungsumgebung)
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
  
Der Login ist durch die Verbindung zur API nun funktionstüchtig, sodass man auf alle Seiten des Editors Zugriff hat. Der Login erfolgt über den Nutzernamen "admin" und dem Passwort "s3cret" (kann in der `docker-compose.yml`-Datei der API angepasst werden). 
Der Editor kann nun währen der Laufzeit verändert werden. Durch Speichern der Änderungen wird der Editor im Browser aktualisiert. Für Anzeige von Änderungen an der API muss der Docker-Container neu gestartet werden.

**mögliche Probleme beim Einrichten des Projektes:**
- npm not found -> Node.js nicht installiert
- Firefox zeigt manchmal nicht alle Elemente der Oberfläche an -> Empfehlung: Chrome oder Edge für die Entwicklung benutzen