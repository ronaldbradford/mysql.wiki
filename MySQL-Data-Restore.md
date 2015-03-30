A successful production restore is a two part process.  

1. Restore the static database backup
1. Restore to a given point-in-time (generally NOW, or a close to NOW as possible)

For testing purposes, you may only wish to complete step 1.

Obtain static backup 

On the server that has the [MySQL Data Backup](https://github.com/ronaldbradford/mysql/wiki/MySQL-Data-Backup); or a server with a copy of your backup files; you should first copy this to the machine on which you are performing the database restore. e.g. To copy the backup to coyote to restore: