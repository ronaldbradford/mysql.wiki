# MySQL Data Backup

## Installation

The following steps install a MySQL backup script that currently uses [mysqldump](https://dev.mysql.com/doc/refman/5.6/en/mysqldump.html) as a means of MySQL backup. This client utility is included with installation of MySQL server.  This script is designed for MySQL environments where there is one general schema. This script is NOT applicable for multi-schema environments.
   
    sudo su -
    cd /opt
    git clone https://github.com/ronaldbradford/mysql.git
    cd mysql
    git rev-parse HEAD

There are various different products and processes to having a good MySQL backup strategy.  Various options are discussed in the Book  [Effective MySQL: Backup and Recovery](http://effectivemysql.com/book/backup-recovery/)

## Updating Scripts

    sudo su -
    cd /opt/mysql
    git pull
    git rev-parse HEAD

## Default Configuration

This script is configurable per MySQL instance. To use the default configuration, run the following:

    sudo su -
    cd /opt/mysql
    cp etc/backup_mysql.cnf.example etc/backup_mysql.cnf
    cp etc/backup_mysql.my.cnf.example etc/backup_mysql.my.cnf
    mysql -uroot -p < sql/create_backup_user.sql

    . etc/backup_mysql.cnf
    mkdir -p ${BACKUP_DIR}
    chown ${USER}:${USER} ${BACKUP_DIR}

NOTE: The default configuration assumes you are backing up a MySQL Master Instance with binary logging enabled.  You can adjust your `etc/backup_mysql.cnf` to correctly configure your database backup for point-in-time recovery.


NOTE: These commands are run as the 'root' OS user however the backup script does not need to executed as that user. Providing the OS user has read permissions to the scripts and configuration, and write permissions to the directory defined BACKUP_DIR, this can be easily configured for a non privileged user.

## Script Syntax

    /opt/mysql/scripts/backup_mysql.sh --help

This will produce the output: 

    Usage: backup_mysql.sh -d <schema> [ -f | -q | -v | --help | --version ]
    Required:
      -d         MySQL Database schema
    Optional:
      -f         Flush Logs before backup
      -q         Quiet Mode
      -v         Verbose logging
      --help     Script help
      --version  Script version (1.1  23-MAR-2015)

    Dependencies:
      common.sh

## Default Operation

    /opt/mysql/scripts/backup_mysql.sh -d mysql

This will produce the output:


    20150328 19:57:26 +0000 INFO  [backup_mysql] Script started (Version: 1.1 23-MAR-2015)
    20150328 19:57:26 +0000 INFO  [backup_mysql] MySQL backup processing of Host 'demo' Schema 'mysql'
    20150328 19:57:26 +0000 INFO  [backup_mysql] Generating 'mysql' schema definition
    20150328 19:57:26 +0000 INFO  [backup_mysql] Generating 'mysql' objects definition
    20150328 19:57:26 +0000 INFO  [backup_mysql] Generating 'mysql' data with additional options ' '
    20150328 19:57:26 +0000 INFO  [backup_mysql] -rw-r--r-- 1 root root 543K Mar 28 19:57 /backup/mysql.data.20150328.sql
    20150328 19:57:26 +0000 INFO  [backup_mysql] 7eca74b21812eccd4c35e3edea2bf315 /backup/mysql.data.20150328.sql
    20150328 19:57:26 +0000 INFO  [backup_mysql] -rw-r--r-- 1 root root 147K Mar 28 19:57 /backup/mysql.data.20150328.sql.gz
    20150328 19:57:26 +0000 INFO  [backup_mysql] 4ce684101df3e31d4d049508bf1d2d71 /backup/mysql.data.20150328.sql.gz
    20150328 19:57:26 +0000 INFO  [backup_mysql] Script completed successfully (0 secs)


You can verify this output with:

    . /opt/mysql/etc/backup_mysql.cnf
    ls -l ${BACKUP_DIR}

    total 204
    -rw-r--r-- 1 root root      0 Mar 28 19:52 backup.log
    -rw-r--r-- 1 root root 168201 Mar 28 19:52 mysql.data.20150328.sql.gz
    -rw-r--r-- 1 root root   1436 Mar 28 19:52 mysql.objects.20150328.sql
    -rw-r--r-- 1 root root  30984 Mar 28 19:52 mysql.schema.20150328.sql

To test the backup script in non interactive mode (e.g. to simulate cron usage)

    echo "/opt/mysql/scripts/backup_mysql.sh -d mysql" | at now

This will redirect output to `${BACKUP_DIR}/backup.log`

    $  ls -l /backup/
    total 208
    -rw-r--r-- 1 root root   1020 Mar 28 19:52 backup.log
    -rw-r--r-- 1 root root 168202 Mar 28 19:52 mysql.data.20150328.sql.gz
    -rw-r--r-- 1 root root   1436 Mar 28 19:52 mysql.objects.20150328.sql
    -rw-r--r-- 1 root root  30984 Mar 28 19:52 mysql.schema.20150328.sql
    $ cat /backup/backup.log
    ...

To view which schemas exist in your MySQL Instance

    mysql --defaults-file=/opt/mysql/etc/backup_mysql.my.cnf -e "SHOW SCHEMAS"

The output will look similar to the following:

    +--------------------------+  
    | Database                 |
    +--------------------------+
    | information_schema       |
    | demo_schema              |
    | mysql                    |
    | performance_schema       |
    +--------------------------+

The backup command for this MySQL instance would be:


    /opt/mysql/scripts/backup_mysql.sh -f -d demo_schema

NOTE: the `-f` option flushes the binary logs which is helpful for backup of the MySQL binary logs.  
This also provides a best guess when restoring a database without knowing the position of the MySQL binary log for point-in-time recovery, or for when creating a replication slave.

## Scheduling

The backup script should be run in 'cron' on a daily basis. An example setup to run at 3am is:

    $ crontab -l
    # m h  dom mon dow   command 
    0 3 * * * /opt/mysql/scripts/backup_mysql.sh -f -d demo_schema

