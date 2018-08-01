Esse arquivo ainda não está completo, estou **fazendo ...**


Clone o projeto na pasta dos seus projetos:
exemplo: 

`cd /home/fabiano/projetos git clone https://github.com/FabianoAlmeidaMelo/rebanho.git`

Você vai precisar de uma arquivo chamado **.env**, que não é versionado
(se usar a mesma SECRET_KEY, as senhas dos users das fixtures funcionarão), exemplo:

```
SECRET_KEY==ve=gli%pi@)@lbot&_g94ddgyye3)a&lwwamoa6xz5!w4oinfg
DEBUG=True

ALLOWED_HOSTS=127.0.0.1, .localhost, .

DATABASE_NAME=jetbovgis
DATABASE_USER=seu_user
DATABASE_PASS=sua_senha
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_ENGINE=django.db.backends.postgresql_psycopg2

EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=localhost
EMAIL_PORT=25
EMAIL_USE_TLS=False
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=

#AWS S3
DEFAULT_FILE_STORAGE=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
STATICFILES_STORAGE=

```


posição do arquivo **.env**

```
├── rebanho
    └── rebanho
        ├── media
        ├── README.md
        └── rebanho
            ├── aws_storage_classes.py
            ├── manage.py
            ├── media
            ├── rebanho
            │   ├── core
            │   ├── /*.env
            │   ├── /*.settings.py
```
Crie um virtualenv com python 3.5

`mkvirtualenv jetbov -p python3.5`

Com o virtualenv ativo, acesse a pasta requirements e rode o comando:

`pip install -r base.txt`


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
Rode as migrações:

`python manage.py migrate`

carregue as fixtures

`python manage.py loaddata core`

`python manage.py loaddata propriedades`