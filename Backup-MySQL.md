# Backup MySQL

## Installation

The following steps install the backup script that currently uses mysqldump as a means of MySQL backup.
   
    sudo su -
    cd /opt
    git clone https://github.com/ronaldbradford/mysql.git
    cd mysql
    git rev-parse HEAD

There are various different products and processes to having a good MySQL backup strategy.  Various options are discussed in the Book  [Effective MySQL: Backup and Recovery](http://effectivemysql.com/book/backup-recovery/)