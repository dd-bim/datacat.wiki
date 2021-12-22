Um von dem aktuellen Datenbestand eine Sicherung (Backup) anzulegen, kann ein Cronjob-Befehl verwendet werden. Mit dessen Hilfe werden die Inhalte des /data-Ordners der Datenbank in ein neues Verzeichnis gespeichert. Diese Speicherung kann einmalig oder mittels eines 'crontab' auch automatisiert durchgeführt werden. Bei Bedarf kann die gewünschte Sicherungskopie wieder hergestellt werden.

## Backup
### Einmalig
1. Verbindung über SSH (In Windows: PuTTY) zum Server herstellen
2. Zum /backup-Verzeichnis navigieren
```shell
$ cd /
$ cd /backup
```
3. Backup von Datenbank erstellen
```shell
$ sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-datact-backup.tar.gz /var/opt/datacat/data.bak/.
```
oder (je nach Server)
```shell
$ sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-landbim-backup.tar.gz /var/opt/www.landbim.org/data/.
```
### Automatisiert

Nützliche Befehle:
  * Auflistung aller Cronjobs: `$ sudo crontab -l`
  * Bearbeitung der crontab-Datei: `$ sudo crontab -e`
  * Löschen eines Cronjobs: `$ sudo crontab -r`

Aktuell auf datacat.org laufende Backups
```shell
$ 3 3 * * * cronic docker run --rm --volumes-from datacatdb -v /backup:/backups ubuntu bash -c 
"cd /data && tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-datact-backup.tar.gz ."
```
```shell
$ 3 4 */5 * * cronic docker run --rm --volumes-from rasdb -v /backup:/backups ubuntu bash -c 
"cd /data && tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-ras-datact-backup.tar.gz ."
```
Erläuterung des Befehls:
* Die ersten 5 Zeichen geben an, in welcher Regelmäßigkeit das Backup durchgeführt werden soll:
  * Minute (0 - 59)
  * Stunde (0 - 23)
  * Tag im Monat (1 - 31)
  * Monat (1 - 12)
  * Tag der Woche (0 - 7)
  * In diesem Fall jeden Tag der Woche, jeden Monat, jeden Tag um 03:03 Uhr bzw. jeden 5. Tag um 04:03 Uhr.
* Ausführung als docker-Befehl: ``cronic docker run``
* Kopieren von docker-Volume 'datacatdb': ``--rm -- volumes-from datacatdb``
* Einfügen in backup-Verzeichnis: ``-v /backup:/backups``
* Ausführung des Folgenden in bash-Konsole: ``ubuntu bash -c ``
* Navigieren in data-Verzeichnis: ``"cd /data ``
* Packen der Inhalte in tar-Paket: ``&& tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-datact-backup.tar.gz ."`` 

## Wiederherstellung
* Server stoppen um Datenbank sicher zu überschreiben
```shell
$ docker stop CONTAINER-ID
```
* Backup wird aus tar-Datei geladen (alles wird überschrieben)
```shell 
$ docker run --rm --volumes-from db -v ~/backups:/backups ubuntu \
  bash -c "cd /data && tar xfvz /backups/2021-02-21-14-19-35-datact-backup.tar.gz ."
```
* Server Neu starten
```shell
$ docker start CONTAINER-ID
```