Se você ainda não carregou as fixtures

```
python manage.py loaddata core
python manage.py loaddata propriedades
```
Para fazer login e e acessar o sistema pela interface web, usuário proprietário de Fazenda:

`username: falmeidamelo@uol.com.br password: 1`

------------------------------------------------------------------
## aberta

consulta às pesagens de uma Fazenda passando apenas o **CNPJ** (browser)

`http://localhost:8000/api-cnpj_pesagens_list/61675372000102/`

Ou usando **http** no terminal:

`http http://localhost:8000/api-cnpj_pesagens_list/61675372000102/`

-------------------------------------------------------------------
## login

consulta às pesagens de uma animal, passando o **brinco e fazendo login** (via terminal com **http**):

`http -a falmeidamelo@uol.com.br:1 GET http://localhost:8000/api-brinco_auth_pesagens_list/FVC12345/`


consulta de pesagem de animal, **pelo brinco**, passando a url no browser, estando **logado** no sistema:

`http://localhost:8000/api-brinco_auth_pesagens_list/FVC12345/`

------------------------------------------------------------------
## Token

Consulta as pesagens de um animal, passando apenas o **brinco** e o **token** , no terminal com o **curl**

`curl -X GET http://127.0.0.1:8000/api-brinco_token_pesagens_list/FVC12345/ -H 'Authorization: Token 3f15cf9ae7777197d0d2ed017b3d39f44fe34468'`

Ou  no **browser**:

`http://localhost:8000/api-brinco_token_pesagens_list/FVC12345/?token:3f15cf9ae7777197d0d2ed017b3d39f44fe34468`

------------------------------------------------------------------

se não usou a mesma secretkey do exemplo de arquivo .env, terá de setar nova senha


Testes:

`python manage.py test`