## Data Ingestion with Sqoop / HDFS / Hive / Spark

### Sqoop

```
sqoop import --connect jdbc:mysql://namenode/sakila --username root --table customer --as-parquetfile --compress --compression-codec snappy --delete-target-dir --warehouse-dir /user/hive/warehouse
sqoop import --connect jdbc:mysql://namenode/sakila --username root --table address --as-parquetfile --compress --compression-codec snappy --delete-target-dir --warehouse-dir /user/hive/warehouse
sqoop import --connect jdbc:mysql://namenode/sakila --username root --table city --as-parquetfile --compress --compression-codec snappy --delete-target-dir --warehouse-dir /user/hive/warehouse
```

### Hive

```
create database sakila;

create external table sakila.customer(customer_id int, store_id int, first_name String, last_name String,
email String, address_id int, active Boolean, create_date bigint, last_update bigint)
stored as parquetfile
location '/user/hive/warehouse/customer';

create external table sakila.address(address_id int, address String, address2 String, district String,
city_id int, postal_code String, phone String, last_update bigint)
stored as parquetfile
location '/user/hive/warehouse/address';

create external table sakila.city(city_id int, city String, country_id int, last_update bigint)
stored as parquetfile
location '/user/hive/warehouse/city';
```

### Spark - Scala

```
val customerDF = spark.read.table("sakila.customer")
customerDF.printSchema()
customerDF.show()

val addressDF = spark.read.parquet("hdfs:///user/hive/warehouse/address")
addressDF.printSchema
addressDF.show()

val cityDF = spark.read.table("sakila.city")
cityDF printSchema
cityDF show

```

#### Inner Join

```
val customerAddressDF = customerDF.join(addressDF, customerDF("address_id") === addressDF("address_id")).drop(customerDF("address_id")).drop(addressDF("last_update"))
```

* Saving joined dataframe on Hive 

```
customerAddressDF.write.saveAsTable("sakila.customer_address")
```

#### Exercises – Join and Schema
```
val alunosDF = spark.read.option("header", true).option("inferSchema", true).csv("file:///home/hdpuser/data/escola/alunos.csv")

val cursosDF = spark.read.option("header", true).option("inferSchema", true).csv("file:///home/hdpuser/data/escola/cursos.csv")

val alunos_cursosDF = alunosDF.join(cursosDF.withColumnRenamed("nome", "nome_curso"), alunosDF("id_curso") === cursosDF("id_curso")).drop(alunosDF("id_curso")).drop(alunosDF("nivel"))

alunos_cursosDF.printSchema

val options = Map("path" -> "/user/hive/warehouse") 
alunos_cursosDF.write.options(options).format("parquet").saveAsTable("dcruz.tb_alunos_cursos")
```