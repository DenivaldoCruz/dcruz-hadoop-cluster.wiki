## Commands

```
$ sqoop <comando>
help
version
import
import-all-tables
export
validation
job
metastore
merge
codegen
create-hive-table
eval
list-databases
list-tables
```

### Basic commands

```
$ sqoop version

In case an erro occurs with Accumulo
ls /usr/lib/hive
ACCUMULO_HOME=/usr/lib/hive

$ sqoop help
$ sqoop help import
--connect, --connect-manager, --driver, --hadoop-mapred-home, --help, --password-file, -P, --password, --username, --verbose, ...                

$ sqoop import-all-tables
```
### DB Connection
1. Connection info
* Database type (MySQL, Oracle etc)
* Hostname
* Port number
* Database Name (list-databases)

2. Command
  --connect <connection> \
  --username <user> \
  --password <pass>

### Listing database and tables

#### 1. Listing databases

```
sqoop list-databases \
  --connect jdbc:mysql://localhost:port \
  --username usuario \
  --password senha
```

#### 2. Listing tables

```
sqoop list-tables \
  --connect jdbc:mysql://localhost:port/BD \
  --username <user> \
  --password <pass>
```

### Queries

#### 1. Running queries on databases

```
 $ sqoop eval \
--connect jdbc:mysql://localhost/employees \ 
--username=root \
--password=cloudera \
--query "SELECT * FROM employees limit 15"
```

#### 2. Creating table

```
$ sqoop eval --connect jdbc:mysql://localhost/employees \
 --query "create table setor(cod int(2), name varchar(30))"

$ sqoop eval --connect jdbc:mysql://localhost/employees \
 --query "describe setor"
```

#### 3. Inserting row in table

```
$ sqoop eval --connect jdbc:mysql://localhost/employees \
--query "insert into setor values(1,'vendas')"
```

#### 4. Querying table

```
sqoop eval --connect jdbc:mysql://localhost/employees \
 --query "select * from setor"

sqoop eval --connect jdbc:mysql://localhost/employees \
 --query "select * from employees where first_name like ‘A’"
```

### Importing Data

#### 1. Importing data from RDBMS into HDFS

```
$ sqoop import --connect jdbc:mysql://localhost \
--username=<user> \
--password=<pass>

$ sqoop import --connect jdbc:mysql://localhost \
--username=<user> \
--passwordFile ${user.home}/ .password
```

#### 2. Importing table, column and row

* table: Imports only a table

```
$ sqoop import --table employees \
--connect jdbc:mysql://namenode/employees \
--username=root \
--password=cloudera 
```

* columns: Imports specific columns

```
$ sqoop ... --columns "id,last_name"
```

* where: Import specific rows

```
$ sqoop ... --where "state='SP'"
```

Note: In case you face some problem while importing with table option, try to run the following commands on mysql:

mysql> GRANT ALL PRIVILEGES ON *.* TO ''@'namenode.hadoop' WITH GRANT OPTION;
mysql>GRANT ALL PRIVILEGES ON *.* TO ''@'datanode1.hadoop' WITH GRANT OPTION;
mysql>GRANT ALL PRIVILEGES ON *.* TO ''@'datanode2.hadoop' WITH GRANT OPTION;

#### 4. Storing in a different directory

By default, Sqoop stores data in home directory on HDFS. Ex. /user/<username>/<tablename>

* --target-dir: To store data in a specific directory

```
$ sqoop ... --target-dir /user/cloudera/db
```

* --warehouse-dir: To store date in base directory

```
$ sqoop ... --warehouse-dir /user/cloudera/db
```

#### 5. Storing in a existing directory

By default, Sqoop fails importing data if the target directory already exists.

* -delete-target-dir: Overwrites the existing directory

```
$ sqoop ... --warehouse-dir /user/cloudera/db -delete-target-dir
```

* -append: Appends data in the existing directory.

```
$ sqoop ... --warehouse-dir /user/cloudera/db -append
```

#### 6. Different delimiters

By default, Sqoop generates text files with fields splitted by commas and lines terminated by \n.
--fields-terminated-by <delimitador>
--lines-terminated-by <delimitador>

Specify delimiter
‘anything’, \b (backspace), \n (newline), \t (tab), \0 (NUL)

$ ... --fields-terminated-by "\t"

#### 7. Quantidade de  Mapeadores

* -m, ou –num-mappers - Quantidade de mapeadores:

```
$ sqoop ... -m 2
```

* Division applied by primary key: -num-mappers 8

* Divide mappers in a column without key: -split-by

```
$ sqoop … -split-by: id
```

* Not numeric column type:

```
$ sqoop … –split-by: name
```

#### 8. Data format

By default, Sqoop stores data in text format.

* Text format file (Default)
```
$ sqoop … --as-textfile
```

* Parquet file format
```
$ sqoop … --as-parquetfile
```

* Avro file format
```
$ sqoop …  --as-avrodatafile
```

* Sequence file format
```
$ sqoop …  --as-sequencefile
```

#### 9. Compression

By default, Sqoop compress data by gzip.

* Gzip
* Deflate
* Snappy
* Others

Supported codecs: /etc/hadoop/conf/core-site.xml

--compression-codec: Compress file

```
$ --compress --compression-codec 
--compress --compression-codec=snappy
--compress --compression-codec=gzip  
--compress --compression-codec=bzip2 
--compress --compression-codec=deflate
--compress --compression-codec=lz4
```

#### 10. Blank fields in DB

By default, Sqoop imports null data as null string

* Defined value for a numeric null field.

```
$ sqoop … --null-non-string '-1'
```

* Defined value for a string null field.
```
$ sqoop … --null-string 'NA'
```

```
$ sqoop … --null-non-string '\\N' \
--null-string ‘\\N’
```

#### 10. Incremental Load

Append data to an existing dataset on HDFS.

* Append

```
$ sqoop ... --append --where ‘id_venda > 10’
```

* Overwrite data in relation of a column and id of a growing value

```
$ sqoop … --incremental append \
--check-column id_venda \
--last-value 50
```

* Overwrite data in relation of a column and date/time value

```
$ sqoop … --incremental lastmodified \
--check-column data_venda \
--last-value '2019-01-18'
```
