## Transfer zwischen datacat.org und lokaler Instanz

**Voraussetzung:** Erfolgreiche Durchführung des [Leitfaden zur lokalen Installation der datacat API und des datacat editors für die Entwicklung unter Windows](https://github.com/dd-bim/datacat/wiki/Leitfaden-zur-lokalen-Installation-der-datacat-API-und-des-datacat-editors-f%C3%BCr-die-Entwicklung-unter-Windows)

**Voraussetzung:** Wenn der Datenbestand von datacat.org gewünscht ist, besteht zur Zeit noch nicht die Möglichkeit diesen Import-Fertig zu exportieren. Für den Erhalt des tagesaktuellen Datenbestandes wenden Sie sich bitte an robin.seeling2@htw-dresden.de.

1. Backend über Docker oder Visual Studio Code starten:

````$ docker-compose up -d````

2. Container-ID der Datenbank (neo4j:4.1) ermitteln:

````$ docker ps````

3. Überschriebene Dateien können nicht wieder hergestellt werden, daher wird Backup empfohlen:

````$ docker cp CONTAINER_ID:/var/lib/neo4j/data/. EIGENER_PFAD\backup````

4. datacat.org-Datenbestand in lokale Datenbank schreiben:

````$ docker cp EIGENER_PFAD/data/. CONTAINER_ID:/var/lib/neo4j/data/````

## Transfer zwischen zwei lokalen Instanzen