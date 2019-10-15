### Commands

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

#### Basic commands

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
#### DB Connection
1. Connection info
* Database type (MySQL, Oracle etc)
* Hostname
* Port number
* Database Name (list-databases)

2. Command
  --connect <connection> \
  --username <user> \
  --password <pass>

#### Listing database and tables

1. Listing databases

```
sqoop list-databases \
  --connect jdbc:mysql://localhost:port \
  --username usuario \
  --password senha
```

2. Listing tables

```
sqoop list-tables \
  --connect jdbc:mysql://localhost:port/BD \
  --username <user> \
  --password <pass>
```