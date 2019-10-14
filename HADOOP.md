# Commands
## HDFS
### Inicialização do Hadoop
* To start Hadoop you must prepare (format) the machine to receive the data. 
```$HADOOP_HOME/bin/hadoop namenode -format```

* Start NameNode daemon and DataNode daemon:
```$HADOOP_HOME/sbin/start-dfs.sh```

NameNode - http: // localhost: 50070 /

* Start the ResourceManager daemon and the NodeManager daemon:
```$HADOOP_HOME/sbin/start-yarn.sh```

ResourceManager - http: // localhost: 8088 /

* list JVM processes
```$ jps```

* HDFS File System Verification
```$HADOOP_HOME/bin/hdfs fsck /```

### Main commands
Similar to Linux, but it starts with “hadoop fs” or “hdfs dfs (currently used)”
```hadoop fs - <command> [arguments]```

Different systems
HDFS, Local FS, WebHDFS, S3 FS, and others
```hdfs dfs - <command> [arguments]```

#### HDFS system
```
$HADOOP_HOME/bin/hadoop fs -help
$HADOOP_HOME/bin/hdfs dfs -help

$ export PATH = $PATH:/usr/local/hadoop/sbin/:/usr/local/hadoop/bin/
$HADOOP_HOME/bin/hdfs dfs -help ls
```
* Create directory
```$HADOOP_HOME/bin/hdfs dfs mkdir <directory>```

* Removal
```
$HADOOP_HOME/bin/hdfs dfs rm <src>

Arguments 
-r: Delete Directory 
-skipTrash: Permanently Remove
```
  
* Empty the trash
```$HADOOP_HOME/bin/hdfs dfs expunge```

* List directory
```
$HADOOP_HOME/bin/hdfs dfs ls <directory>

Recursive: -R
```

* View file contents
```$HADOOP_HOME/bin/hdfs dfs cat <file>```

#### Send Local / HDFS

* Upload file or directory

```
$HADOOP_HOME/bin/hdfs dfs put <src> <dst> (most used)

Arguments
-p: Preserve attributes (access and modification times, ownership and permissions)
-f: Override the destination if it already exists.
-l: Forces a replication factor of 1
-d: Ignore temporary file creation with suffix. <dst> ._COPYING_.

$HADOOP_HOME/bin/hdfs dfs copyFromLocal <src> <dst>
```

* Move file or directory

Put that deletes of the place
```
$HADOOP_HOME/bin/hdfs dfs moveFromLocal <src> <dst>
```
