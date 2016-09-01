## MYSQL

### Create a database

### Dump a database

Save the content of your database either with the interface or with command lines.

####In command line
 
First, you need to install mysqldump (if it's not already installed on your system)  
`$ sudo apt-get install mysqldump`

Than, you can export a single database without UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql`

Or, you can export a single database with UTF-8 encoding  
`$ mysqldump -u root -p [base_name] > [backup_name].sql –default-character-set=utf8`   

> More information about Mysqldump on the [MySQL 5.7 Reference Manual](http://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) pages

 