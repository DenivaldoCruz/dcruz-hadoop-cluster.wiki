## Part 1

### Reading Data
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

### Inner Join

```
val customerAddressDF = customerDF.join(addressDF, customerDF("address_id") === addressDF("address_id")).drop(customerDF("address_id")).drop(addressDF("last_update"))
```

#### Saving joined dataframe on Hive 

```
customerAddressDF.write.saveAsTable("sakila.customer_address")
```

### Exercises – Join and Schema
```
val alunosDF = spark.read.option("header", true).option("inferSchema", true).csv("file:///home/hdpuser/data/escola/alunos.csv")

val cursosDF = spark.read.option("header", true).option("inferSchema", true).csv("file:///home/hdpuser/data/escola/cursos.csv")

val alunos_cursosDF = alunosDF.join(cursosDF.withColumnRenamed("nome", "nome_curso"), alunosDF("id_curso") === cursosDF("id_curso")).drop(alunosDF("id_curso")).drop(alunosDF("nivel"))

alunos_cursosDF.printSchema

val options = Map("path" -> "/user/hive/warehouse") 
alunos_cursosDF.write.options(options).format("parquet").saveAsTable("dcruz.tb_alunos_cursos")

alunosDF.write.mode(org.apache.spark.sql.SaveMode.Overwrite).option("compression", "snappy").parquet("hdfs://namenode:8020/user/denivaldo/trainning/alunos_parquet_snappy")
```

### Spark SQL Queries

#### Views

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

#### API Catalog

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

#### SQL queries x DataFrame transformation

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

## Part 2

### RDD

## Part 3

### Datasets

#### Creating dataset from RDD

```
case class Aluno(id: String, nome: String)

val alunosRDD = sc.textFile("file:///home/hdpuser/data/escola/alunos.csv").map(_.split("\n")).map(_(0).split(",")).filter(_(0)!="id_discente").map(x => Aluno(x(0), x(1)))

scala> val alunosDS = spark.createDataset(alunosRDD)
alunosDS: org.apache.spark.sql.Dataset[Aluno] = [id: string, nome: string]

scala> alunosDS.printSchema
root
 |-- id: string (nullable = true)
 |-- nome: string (nullable = true)

scala> println(alunosDS.first)
Aluno(18957,"ABELARDO DA SILVA COELHO")

#### Saving Dataset

alunosDS.write.json("alunos_df_json")
```

#### Creating dataset from DataFrame

```
case class Aluno(id: String, nome: String)

scala> val alunosDF = spark.read.json("alunos_df_json")
alunosDF: org.apache.spark.sql.DataFrame = [id: string, nome: string]           

scala> val alunosDS = alunosDF.as[Aluno]
alunosDS: org.apache.spark.sql.Dataset[Aluno] = [id: string, nome: string]

scala> alunosDS.show
+-----+--------------------+
|   id|                nome|
+-----+--------------------+
|18957|"ABELARDO DA SILV...|
|  553|"ABIEL GODOY MARI...|
|17977|"ABIGAIL ANTUNES ...|
|16613|"ABIGAIL FERNANDA...|
|17398|"ABIGAIL JOSIANE ...|
+-----+--------------------+
only showing top 20 rows

```

#### Transformations

Typed transformations which create a new Dataset:
* Filter
* Distinct
* Limit
* Sort
* groupByKey

Non typed transformations return non typed DataFrames or columns.
It does not preserve the data type of the parent Dataset.
* Join
* groupBy
* Col
* Drop
* Select

#### Transformation Examples

* Typed: Dataset
* Not typed: DataFrame

```
scala> val sortedDS = alunosDS.sort("nome") 
sortedDS: org.apache.spark.sql.Dataset[Aluno] = [id: string, nome: string]

scala> val nomeDF = alunosDS.select("nome")
nomeDF: org.apache.spark.sql.DataFrame = [nome: string]

scala> val combineDF = alunosDS.sort("nome").where("id > 10").select("nome")
combineDF: org.apache.spark.sql.DataFrame = [name: string]
```

## Part 4

### Applications

#### Running a Spark Application

``
spark-submit --class NameList MyJarFile.jar people.json namelist/
``

Submit options:

* master: local, yarn, mesos or spark standalone
* jars: to add jar files
* driver-java-options: parameters for JVM driver
* deploy-mode: client or cluster
* driver-memory: Allocated memory for the spark driver (1G)
* executor-memory: Allocated memory for an application
* num-executors: Number of executors to start up an application
* driver-cores: Number of allocated cores for a spark driver
* queue: to run in Yarn queue
* help

### Spark Streaming

#### Basic Concepts

Create a 2 seconds interval context

```
scala> import org.apache.spark.SparkContext  \\ shell não

scala> import org.apache.spark.streaming._

scala> val sc = new SparkContext() \\ shell não

scala> val ssc = new StreamingContext(sc,Seconds(2))

```
Create a Dstream to capture session data on localhost port 9999 

```
scala> val dstr = ssc.socketTextStream("localhost", 9999)
```

Create a MapReduce in Spark to count words

```
scala> val palavras = dstr.flatMap(_.split("\\W"))

scala> val contarP = palavras.map((_,1)).reduceByKey(_ + _)

scala> contarP.print()
```

Start created context

Send messages to port 9999 and receive on Spark

```
scala>  ssc.start()

scala>  ssc.awaitTermination()
```

### Spark Streaming Kafka

#### Location Strategies

* PreferConsistent: Distribute Partitions Evenly Among Available Executors
* PreferBrokers: If your executors are on the same hosts as your kafka brokers
* PreferFixed: Specify an explicit partition-to-host mapping

#### Consumer Strategies

* Subscribe: Subscribe to a fixed collection of topics
* SubscribePattern: Use a regex to specify topics of interest.
* Assign: Specify a fixed collection of partitions

#### Kafka parameters

Use Kafka API for Configuration

```
 val kafkaParams = Map[String, Object](
      "bootstrap.servers" -> "localhost:9092",//2181",
      "key.deserializer" -> classOf[StringDeserializer],
      "value.deserializer" -> classOf[StringDeserializer],
      "group.id" -> "app-teste",
      "auto.offset.reset" -> "earliest",
      "enable.auto.commit" -> (false: java.lang.Boolean)
    )
```

#### Topic and DStream creation

Use Kafka Strategy

```
val topics = Array("topicA")
    val dstream = KafkaUtils.createDirectStream[String, String](
      ssc,
      LocationStrategies.PreferConsistent,
      ConsumerStrategies.Subscribe[String, String](topics, kafkaParams)
    )
```

#### Configure Offsets

OffsetRange (topic, partition, inclusive starting offset, exclusive ending offset)

```
val offsetRanges = Array(
      OffsetRange("topicA", 0, 0, 100),
      OffsetRange("topicA", 1, 0, 100)
    )
```

#### Visualizar DStream

Define topic ranges and variables

```
dstream.foreachRDD { rdd =>
      // Get the offset ranges in the RDD
      val offsetRanges = rdd.asInstanceOf[HasOffsetRanges].offsetRanges
      for (o <- offsetRanges) {
        println(s"${o.topic} ${o.partition} offsets: ${o.fromOffset} to ${o.untilOffset}")
      }
    }
```

#### Spark submit

Add Kafka Package

``--packages org.apache.spark: spark-streaming-kafka- <kafka version> _ <scale version>: <park version>``

Example

Kafka 0.10.2

```
$ locate /libs/kafka-clients
/usr/lib/kafka/libs/kafka-clients-0.10.2-kafka-2.2.0.jar
```

Scala 2.11.12
Spark 2.4.3

```
$ spark-submit --packages org.apache.spark:spark-streaming-kafka-0-10_2.11: 2.4.3 --class AppKafka target/scala-2.11/example_2.11-0.1.jar
```


