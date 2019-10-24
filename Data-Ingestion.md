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

#### Spark SQL Queries

**Views**

```
scala> val alunosDF = spark.read.option("header", true).option("inferSchema", true).csv("file:///home/hdpuser/data/escola/alunos.csv")
alunosDF: org.apache.spark.sql.DataFrame = [id_discente: int, nome: string ... 5 more fields]

scala> alunosDF.createOrReplaceTempView("alunosView")

scala> val alunosViewDF = spark.sql("select * from alunosView where nivel = 'G'")
alunosViewDF: org.apache.spark.sql.DataFrame = [id_discente: int, nome: string ... 5 more fields]

scala> alunosViewDF.show(5)
+-----------+--------------------+------------+----------------+-----+-----------------+--------+
|id_discente|                nome|ano_ingresso|periodo_ingresso|nivel|id_forma_ingresso|id_curso|
+-----------+--------------------+------------+----------------+-----+-----------------+--------+
|      18957|ABELARDO DA SILVA...|        2017|               1|    G|            62151|   76995|
|      28508|   ABNER NUNES PERES|        2019|               1|    G|            37350|  181097|
|      18693|ACSA PEREIRA RODR...|        2017|               1|    G|            62151|   77498|
|      26367|ADALBERTO SEIDEL ...|        2019|               1|    G|            34132|   79131|
|      25120|ADÃO VAGNER DOS S...|        2018|               1|    G|            62151|  283646|
+-----------+--------------------+------------+----------------+-----+-----------------+--------+
only showing top 5 rows

```

**API Catalog**

```
scala> spark.catalog.listDatabases.show()
+-------+--------------------+--------------------+
|   name|         description|         locationUri|
+-------+--------------------+--------------------+
|  dcruz|                    |hdfs://namenode:9...|
|default|Default Hive data...|hdfs://namenode:9...|
| sakila|                    |hdfs://namenode:9...|
+-------+--------------------+--------------------+

scala> spark.catalog.setCurrentDatabase("dcruz")

scala> spark.catalog.listTables.show()
+----------------+--------+-----------+---------+-----------+
|            name|database|description|tableType|isTemporary|
+----------------+--------+-----------+---------+-----------+
|          alunos|   dcruz|       null| EXTERNAL|      false|
| tab_juros_selic|   dcruz|       null|  MANAGED|      false|
|tb_alunos_cursos|   dcruz|       null| EXTERNAL|      false|
+----------------+--------+-----------+---------+-----------+

scala> val alunosCursos = spark.sql("select * from tb_alunos_cursos")

```

**SQL queries x DataFrame transformation**

```
// SQL queries
scala> val testDF = spark.sql("SELECT * FROM cliente WHERE id = 10255")

// DataFrame transformation
scala> val testDF = spark.read.table("cliente").where("id=10255")

scala> spark.sql("select * from tab_alunos").select($"nome", $"id_discente").show(5)
+--------------------+-----------+
|                nome|id_discente|
+--------------------+-----------+
|ABELARDO DA SILVA...|      18957|
| ABIEL GODOY MARIANO|        553|
|ABIGAIL ANTUNES S...|      17977|
|ABIGAIL FERNANDA ...|      16613|
|ABIGAIL JOSIANE R...|      17398|
+--------------------+-----------+
only showing top 5 rows


scala> 

scala> spark.sql("select * from tab_alunos").select($"nome", $"id_discente").show(5)
+--------------------+-----------+
|                nome|id_discente|
+--------------------+-----------+
|ABELARDO DA SILVA...|      18957|
| ABIEL GODOY MARIANO|        553|
|ABIGAIL ANTUNES S...|      17977|
|ABIGAIL FERNANDA ...|      16613|
|ABIGAIL JOSIANE R...|      17398|
+--------------------+-----------+
only showing top 5 rows


scala> alunosDF.printSchema
root
 |-- id_discente: integer (nullable = true)
 |-- nome: string (nullable = true)
 |-- ano_ingresso: integer (nullable = true)
 |-- periodo_ingresso: integer (nullable = true)
 |-- nivel: string (nullable = true)
 |-- id_forma_ingresso: integer (nullable = true)
 |-- id_curso: integer (nullable = true)


scala> spark.sql("select nome, id_discente, ano_ingresso from tab_alunos where ano_ingresso >= 2018").show(5)
+--------------------+-----------+------------+                                 
|                nome|id_discente|ano_ingresso|
+--------------------+-----------+------------+
|ABIMAEL CHRISTOPF...|      26880|        2019|
|   ABNER NUNES PERES|      28508|        2019|
|ACSA ROBALO DOS S...|      28071|        2019|
|AÇUCENA CARVALHO ...|      21968|        2018|
|ADALBERTO LUFT LU...|      22374|        2018|
+--------------------+-----------+------------+
only showing top 5 rows

scala> spark.sql("select nome, id_discente, ano_ingresso from tab_alunos where ano_ingresso >= 2018 order by nome").show(5)
+--------------------+-----------+------------+                                 
|                nome|id_discente|ano_ingresso|
+--------------------+-----------+------------+
|ABIMAEL CHRISTOPF...|      26880|        2019|
|   ABNER NUNES PERES|      28508|        2019|
|ACSA ROBALO DOS S...|      28071|        2019|
|ADALBERTO LUFT LU...|      22374|        2018|
|ADALBERTO SEIDEL ...|      26367|        2019|
+--------------------+-----------+------------+
only showing top 5 rows

scala> 

scala> spark.sql("select nome, id_discente, ano_ingresso from tab_alunos where ano_ingresso >= 2018 order by nome").count()
res39: Long = 4266    
```

