### Starting Kafka manually

Log in as root (as described above) and executing the command ``"$KAFKA_HOME/bin/kafka-server-start.sh -daemon $KAFKA_HOME/config/server.properties"``

### Creating topics

Kafka topics can be created by any user with root privileges

```
$KAFKA_HOME/bin/kafka-topics.sh --create --zookeeper namenode:2181 --replication-factor 1 --partitions 3 --topic msgtopic
```

### Running producer and sending messages to a topic

```
$KAFKA_HOME/bin/kafka-console-producer.sh --broker-list namenode:9092 --topic msgtopic
```

### Running consumer and reading all messages from a topic

```
$KAFKA_HOME/bin/kafka-console-consumer.sh --bootstrap-server namenode:9092 --topic msgtopic --from-beginning
```

### Kafka With Scala

In your sbt project, add the following library dependency.

``libraryDependencies += "org.apache.kafka" %% "kafka" % "2.1.0"``

####  Publishing messages into Kafka topic

```
import java.util.Properties

import org.apache.kafka.clients.producer._

class Producer {

  def main(args: Array[String]): Unit = {

    writeToKafka("msgtopic")

  }

  def writeToKafka(topic: String): Unit = {

    val props = new Properties()

    props.put("bootstrap.servers", "namenode:9092")

    props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer")

    props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer")

    val producer = new KafkaProducer[String, String](props)

    val record = new ProducerRecord[String, String](topic, "key", "value")

    producer.send(record)

    producer.close()

  }

}
```

####  Consuming messages from Kafka topic

```
import java.util
import org.apache.kafka.clients.consumer.KafkaConsumer
import java.util.Properties
import scala.collection.JavaConverters._

object Consumer extends App {

  consumeFromKafka("msgtopic")

  def consumeFromKafka(topic: String) = {

    val props = new Properties()

    props.put("bootstrap.servers", "localhost:9094")

    props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer")

    props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer")

    props.put("auto.offset.reset", "latest")

    props.put("group.id", "consumer-group")

    val consumer: KafkaConsumer[String, String] = new KafkaConsumer[String, String](props)

    consumer.subscribe(util.Arrays.asList(topic))

    while (true) {

      val record = consumer.poll(1000).asScala

      for (data <- record.iterator)

        println(data.value())

    }

  }

}
```