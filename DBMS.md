## MYSQL

#### Create a database
    mysql> create database if not exists collectory default character set = 'utf8';

#### Show users
    mysql> select * from mysql.user \G;

> If you add \G at the end of the command line, you will be able to see the result in a more readable way.

    mysql> desc mysql.user; // show columns of mysql.user table

### Dump a database

Save the content of your database either with the interface or with command lines.

####Using mysqldump
 
First, you need to install mysqldump (if it's not already installed on your system)  
` $sudo apt-get install mysqldump`

Than, you can export a single database without UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql`

Or, you can export a single database with UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql –default-character-set=utf8`   

> More information about Mysqldump on the [MySQL 5.7 Reference Manual](http://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) pages

### Import a database into MySQL

    $ mysql -u [user] -p [database_name] < [dump_backup].sql

 