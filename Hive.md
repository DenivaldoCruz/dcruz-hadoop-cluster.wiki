## Exercícios

### Exercícios

create external table user(
id int,
name String,
age int
)
partitioned by (data String)
clustered by (id) into 256 buckets
row format delimited
fields terminated by '\t'
lines terminated by ‘\n’
stored as textfile
location '/user/cloudera/data/client’;


Exercicio 01

Criar a pasta /user/aluno/<nome>/data/nascimento no HDFS
Criar e usar o Banco de dados <nome>
Criar uma tabela externa no Hive com os parâmetros:
Tabela: nascimento
Campos: nome (String), sexo (String) e frequencia (int)
Partição: ano
Delimitadores:
Campo ‘,’
Linha ‘\n’
Salvar
Tipo do arquivo: texto
Local: '/user/aluno/<nome>/data/nascimento’
Adicionar partição ano=2015
Enviar o arquivo local “names/yob2015.txt” para o HDFS na pasta /user/aluno/<nome>/data/nascimento/ano=2015
Selecionar os 10 primeiros registros da tabela nascimento
 no Hive
Repita o processo do 4 ao 6 para os anos de 2016 e 2017.

Solução:

create external table nascimento(nome String, sexo String, frequencia int)
partitioned by (ano String)
row format delimited
fields terminated by ','
lines terminated by '\n'
stored as textfile
location '/user/aluno/dcruz/data/nascimento';

alter table nascimento
add partition(ano='2015');

hdfs dfs -put names/yob2015.txt /user/aluno/dcruz/data/nascimento/ano=2015/


alter table nascimento
add partition(ano='2016');

hdfs dfs -put names/yob2016.txt /user/aluno/dcruz/data/nascimento/ano=2016/


alter table nascimento
add partition(ano='2017');

hdfs dfs -put names/yob2017.txt /user/aluno/dcruz/data/nascimento/ano=2017/


Exercicio 03

Verificar se existe o arquivo no HDFS “/user/aluno/<nome>/data/populacaoLA.csv”, senão adiciona-lo
Criar a Tabela Hive no BD <nome>
Tabela interna: pop
Campos:
zip_code - int
total_population - int
median_age - float
total_males - int
total_females - int
total_households - int
average_household_size - float
Propriedades
Delimitadores: Campo ‘,’ | Linha ‘\n’
Sem Partição
Tipo do arquivo: Texto
tblproperties("skip.header.line.count"="1")’
Visualizar a descrição da tabela pop

Solução:

create table pop (
zip_cod int,
total_population int,
media_age float,
total_males int,
total_females int,
total_households int,
average_household_size float
)
row format delimited
fields terminated by ','
lines terminated by '\n'
stored as textfile
tblproperties("skip.header.line.count"="1");

--load data local inpath '/user/aluno/dcruz/data/populacaoLA.csv'

load data inpath '/user/aluno/dcruz/data/populacaoLA.csv'
overwrite into table pop;

create table pop_parquet (
zip_cod int,
total_population int,
media_age float,
total_males int,
total_females int,
total_households int,
average_household_size float
)
stored as parquet;

insert into pop_parquet select * from pop;


create table pop_parquet_snappy (
zip_cod int,
total_population int,
media_age float,
total_males int,
total_females int,
total_households int,
average_household_size float
)
stored as parquet
tblproperties('parquet.compress'='SNAPPY');

insert into pop_parquet_snappy select * from pop;
