# Backup MySQL

## Installation

The following steps install a MySQL backup script that currently uses [mysqldump](https://dev.mysql.com/doc/refman/5.6/en/mysqldump.html) as a means of MySQL backup. This client utility is included with installation of MySQL server.
   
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

