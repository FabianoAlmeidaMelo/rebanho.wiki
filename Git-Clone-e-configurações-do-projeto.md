Esse arquivo ainda não está completo, estou **fazendo ...**


Clone o projeto na pasta dos seus projetos:
exemplo: 

`cd /home/fabiano/projetos git clone https://github.com/FabianoAlmeidaMelo/rebanho.git`

Crie um virtualenv com python 3.5

`mkvirtualenv jetbov -p python3.5`


CRIAÇÃO DO BD (partindo do princípio que você já está com o postgres instalado)

```
##     na linha de comando do shell, acesse com o usuário postgres:

$ sudo su postgres
##     o sistema vai pedir sua senha sudo:

[sudo] password for fabiano: ***********

##     va para linha de comando do postgres com o comando 

$ psql

(9.6.7, servidor 9.3.21)
Digite "help" para ajuda.

### Cria o BD

postgres=# CREATE DATABASE jetbovgis;
CREATE DATABASE

##   conecte-se ao banco:   \connect jetbovgis;

postgres=# \connect 
psql (9.6.7, servidor 9.3.21)
Você está conectado agora ao banco de dados "jetbovgis" como usuário "postgres".

### cire a extensão postgis

jetbovgis=# CREATE EXTENSION postgis;
CREATE EXTENSION

### Antes de sincronizar o BD com o projeto, troque o Owner, ex:

ALTER DATABASE jetbovgis OWNER TO seu_user;                ***** Se ainda não tiver um user crie e de os previlégios:

jetbovgis=# CREATE USER seu_user WITH PASSWORD 'sua_senhar';
jetbovgis=# GRANT ALL PRIVILEGES ON DATABASE "jetbovgis" to seu_user;
GRANT

##  OBS: esse user owner será o mesmo no settings do projeto

```
