To create a backup of the current database, a cronjob command can be used. With its help, the contents of the /data folder of the database are saved in a new directory. This saving can be done once or also automatically by means of a 'crontab'. If necessary, the desired backup can be restored.

## Backup
### One time
1. establish connection via SSH (In Windows: PuTTY) to the server
2. navigate to the /backup directory
```shell
$ cd /
$ cd /backup
```
3. create backup of database
```shell
$ sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-datact-backup.tar.gz /var/opt/datacat/data.bak/.
```
or (depending on the server)
```shell
$ sudo tar cfvz $(date +'%Y-%m-%d-%H-%M-%S')-landbim-backup.tar.gz /var/opt/www.landbim.org/data/.
```

### Automated

Useful commands:
  * Listing of all cronjobs: `$ sudo crontab -l`
  * Editing the crontab file: `$ sudo crontab -e`
  * Deleting a cronjob: `$ sudo crontab -r`

Current backups running on datacat.org
```shell
$ 3 3 * * * cronic docker run --rm --volumes-from datacatdb -v /backup:/backups ubuntu bash -c 
"cd /data && tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-datact-backup.tar.gz ."
```
```shell
$ 3 4 */5 * * cronic docker run --rm --volumes-from rasdb -v /backup:/backups ubuntu bash -c 
"cd /data && tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-ras-datact-backup.tar.gz ."
```
Explanation of the command:
* The first 5 characters specify the regularity of the backup:
  * minute (0 - 59)
  * hour (0 - 23)
  * day of the month (1 - 31)
  * month (1 - 12)
  * day of the week (0 - 7)
  * In this case, every day of the week, every month, every day at 03:03, or every 5th day at 04:03.
* Execution as docker command: ``cronic docker run``.
* Copy from docker volume ``datacatdb``: ``--rm -- volumes-from datacatdb``
* Paste to backup directory: ``-v /backup:/backups``
* Execute the following in bash console: ``ubuntu bash -c``
* Navigate to data directory: ``cd /data``
* Pack contents into tar package: ``&& tar cfvz /backups/$(date +'\%Y-\%m-\%d-\%H-\%M-\%S')-datact-backup.tar.gz ."`` 

## Restore
* Stop server to safely overwrite database
```shell
$ docker stop CONTAINER-ID
```
* backup is loaded from tar file (everything is overwritten)
```shell 
$ docker run --rm --volumes-from db -v ~/backups:/backups ubuntu \
  bash -c "cd /data && tar xfvz /backups/2021-02-21-14-19-35-datact-backup.tar.gz ."
```
* Restart server
```shell
$ docker start CONTAINER-ID
```