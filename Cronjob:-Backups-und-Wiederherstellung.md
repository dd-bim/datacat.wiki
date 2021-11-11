Um von dem aktuellen Datenbestand eine automatisierte Sicherung (Backup) anzulegen, wird ein Cronjob verwendet. In diesem werden die Inhalte des /data-Orderns der Datenbank hinterlegt. Bei Bedarf kann so der entsprechende Datenbestand wieder hergestellt werden.

## Backup
### Einmalig
1. Verbindung über PuTTY zum Server herstellen
2. Zum /backup-Verzeichnis navigieren
```shell
cd /
cd /backup
```
3. Backup von Datenbank erstellen
```shell
sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-datact-backup.tar.gz /var/opt/datacat/data.bak/.
```
oder (je nach Server)
```shell
sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-landbim-backup.tar.gz /var/opt/www.landbim.org/data/.
```
### Automatisiert
## Wiederherstellung