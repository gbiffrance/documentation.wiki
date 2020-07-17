## MYSQL

#### Create a database
    mysql> create database if not exists collectory default character set = 'utf8';

#### Users
    mysql> select * from mysql.user \G; // shows user of MySQL with password and right

> If you add \G at the end of the command line, you will be able to see the result in a more readable way.

    

#### Columns
    mysql> show columns from [table_name]; // shows columns of specific table [table_name]

    mysql> desc [table_name]; // shows columns of [table_name]

#### SQL query result on a external file
    mysql> select first_name, last_name, email from contact 
           into outfile '/tmp/result.csv' 
           fields terminated by ',' 
           enclosed by '"' 
           lines terminated by '\n'; 

> The outfile need to be on the `/tmp` folder because MySQL doesn't have right to write/create in another folder.

### Dump a database

Save the content of your database either with the interface or with command lines.

#### Using mysqldump
 
First, you need to install mysqldump (if it's not already installed on your system)  
` $sudo apt-get install mysqldump`

Than, you can export a single database without UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql`

Or, you can export a single database with UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql –default-character-set=utf8`   

> More information about Mysqldump on the [MySQL 5.7 Reference Manual](http://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) pages

### Import a database into MySQL

    $ mysql -u [user] -p [database_name] < [dump_backup].sql

 