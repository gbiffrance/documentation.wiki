>**Note**:  
For more generic information about Database Management System used in the GBIF France, you can go to the [DataBase Management System (DBMS)](https://github.com/gbiffrance/documentation/wiki/DBMS) chapter.  

### MySQL

MySQL is used as DBMS by the `collectory` tool in order to store metadata information for institution, collection, dataresource, etc. The database's name is `collectory`.  

The GBIF France's MySQL database schema (below) is based on [ALA's schema] (https://github.com/AtlasOfLivingAustralia/collectoryplugin/raw/master/Collectory_schema_20140916.pdf) with small modifications.
In France, we had several issues with encoding and internationalisation. In order to be avoid any error, we recommend you to configure your local variable on your server and your database as UTF-8. 

> **Note**:  
Be sure that the MySQL connexion in the configuration file `collectory-config.properties` stored in `/data/collectory/config` is well encoded in UTF-8.  

    dataSource.url=jdbc:mysql://localhost:3306/collectory?autoReconnect=true&connectTimeout=0&useUnicode=true&characterEncoding=UTF-8

### Cassandra

Data from dateResource are stored in Cassandra and indexed in SOLR. The elements are stored in a keyspace named `occ`. We will give you some commends helpful for using Cassandra in this particular example. For more information, you need to go to the [DBMS](https://github.com/gbiffrance/documentation/wiki/DBMS) chapter.  
- Where occurrence data is stored: `$ cd /data/cassandra/data/occ`
- Connect to cassandra: `$ cassandra-cli`
- Use the ALF's keyspace: `$ use occ;`
- Print a specific record: `[default@occ] get occ where uuid = 'e47e0e31-ff9c-4f31-b598-34f452cb023f';`