## Check status queries

    SELECT *
    FROM INFORMATION_SCHEMA.PROCESSLIST
    WHERE STATE = 'executing';

## Get new id

    select if(isnull(max(`ID`*1)),1,max(`ID`*1)+1) from `TABLE`

## Create columns

    `MYCOLUMN` timestamp NOT NULL default CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP,


## References
* [MySQL Cheat Sheet](http://www.addedbytes.com/cheat-sheets/mysql-cheat-sheet/)

# Create a Database

## To create from scratch

Let me use the following names:
`mydata` as database name, `joe` as user name and `changesoon` as password.

     create database mydata;
     create user joe identified by 'changesoon'; 

     use mysql;
     update user set password=PASSWORD("changesoon") where User='joe';
     grant all privileges on mydata.* to joe@localhost;

     flush privileges;
   
   
## To access from outside

     grant all privileges on mydata.* to joe@'%';
     flush privileges;

# Using non english language

To manage russian characters the better option is user UTF-8.
## String connection
Let me use the following names: `machine` as machine name and `instance` as database instance, 

     jdbc:mysql://machine/instance?useUnicode=true&characterEncoding=UTF-8


## To convert column
Let me use the following names: `customers` as table name and `city` as column name, 

     alter table customers 
     modify city varchar(100) character 
     set utf8 collate utf8_general_ci;


## To query data
Let me use `field` *String* variable with russian characters inside to find a city:
When user like command the option to use is:

     select * from customers
      where city convert('%" + field + "%' using utf8);

# Exporting without data
Let me use `user` as user name, `dbname` as database name and `schema` as schema name to export.

     mysqldump -u user -p --no-data --lock-tables=false dbname | sed 's/ AUTO_INCREMENT=[0-9]*\b//' > schema.sql

[Dumping and importing from/to MySQL in an UTF-8 safe way](http://makandracards.com/makandra/595-dumping-and-importing-from-to-mysql-in-an-utf-8-safe-way)

# Unlock tables
Execute the command to see the process running.

     show processlist;

Execute the command to stop de process where `id` is the process number (column Id), 

     kill id;

# Installation

* [Why jdbc driver must been put in TOMCAT_HOME/lib folder?](http://stackoverflow.com/questions/6981564/why-jdbc-driver-must-been-put-in-tomcat-home-lib-folder)

# Security

* [MySQL Security Best Practices](http://www.greensql.com/content/mysql-security-best-practices-hardening-mysql-tips)
* [Using SSL Connections](http://dev.mysql.com/doc/refman/5.0/en/using-ssl-connections.html)