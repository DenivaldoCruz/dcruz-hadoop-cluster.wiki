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
#### 1. Informações para conexão
* Database type (MySQL, Oracle etc)
* Hostname
* Port number
* Database Name (list-databases)

2. Comando
  --connect <conexão> \
  --username usuario \
  --password senha
