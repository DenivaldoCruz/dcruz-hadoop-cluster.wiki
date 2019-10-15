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
```$HADOOP_HOME/bin/hdfs dfs -mkdir <directory>```

* Removal
```
$HADOOP_HOME/bin/hdfs dfs -rm <src>

Arguments 
-r: Delete Directory 
-skipTrash: Permanently Remove
```
  
* Empty the trash
```$HADOOP_HOME/bin/hdfs -dfs expunge```

* List directory
```
$HADOOP_HOME/bin/hdfs dfs -ls <directory>

Recursive: -R
```

* View file contents
```$HADOOP_HOME/bin/hdfs dfs -cat <file>```

#### From Local to HDFS

* Upload file or directory

```
$HADOOP_HOME/bin/hdfs dfs -put <src> <dst> (most used)

Arguments
-p: Preserve attributes (access and modification times, ownership and permissions)
-f: Override the destination if it already exists.
-l: Forces a replication factor of 1
-d: Ignore temporary file creation with suffix. <dst> ._COPYING_.

$HADOOP_HOME/bin/hdfs dfs -copyFromLocal <src> <dst>
```

* Move file or directory (Put that deletes of the place)
```
$HADOOP_HOME/bin/hdfs dfs -moveFromLocal <src> <dst>
```

#### From HDFS to Local

* Receive file or directory

```
$HADOOP_HOME/bin/hdfs dfs -get <src> <dst>

Arguments: -p, and - f
-ignorecrc: Ignore CRC checks on downloaded file (s).
-crc: Write CRC checksums to downloaded files.
```

* Creates a single merged file.

```
$HADOOP_HOME/bin/hdfs dfs -getmerge <src> <dst>
```

* Move to local (Get deleting HDFS copy)

```
$HADOOP_HOME/bin/hdfs dfs -moveToLocal <src> <localdst>
```

#### HDFS / HDFS

* Copy file or directory

```
$HADOOP_HOME/bin/hdfs dfs -cp <src> <dst>

Arguments: -f and -p
```

* Move file or directory 
(Moving files between file systems is not allowed)

```
$HADOOP_HOME/bin/hdfs dfs -mv <src> <dst>
$HADOOP_HOME/bin/hdfs dfs -mv <file1> <file2> <file3> <dst>
```

* Shows the last 1KB of the file on the console:

```
$HADOOP_HOME/bin/hdfs dfs -tail [-f] <file>
$HADOOP_HOME/bin/hdfs dfs -tail name.txt
$HADOOP_HOME/bin/hdfs dfs -cat name.txt | head -n 1
```

### Extra commands

* Show directory information

```
$HADOOP_HOME/bin/hdfs dfs -stat %r name.txt # replication factor
$HADOOP_HOME/bin/hdfs dfs -stat %o name.txt #block size
```

* Return checksum information from a file ```$HADOOP_HOME/bin/hdfs dfs -checksum <file>```

* Show disk usage ```$HADOOP_HOME/bin/hdfs dfs -du -h <directory>```

* Display free space ```$HADOOP_HOME/bin/hdfs dfs -df -h <directory>```

* Create a timestamp log file ```$HADOOP_HOME/bin/hdfs dfs -touchz <directory>```

* Count number of directories, number of files and file size specified ```$HADOOP_HOME/bin/hdfs dfs -count -h <directory>```

* Change file replication factor ```$HADOOP_HOME/bin/hdfs dfs -setrep <repeats #> <file>```

* Finds all files matching the expression 

```
$HADOOP_HOME/bin/hdfs dfs -find <path> <search> -print

Examples:
hdfs dfs -find / -name data
hdfs dfs -find / -iname Data -print
hdfs dfs -find input / -name \ *. txt -print
```