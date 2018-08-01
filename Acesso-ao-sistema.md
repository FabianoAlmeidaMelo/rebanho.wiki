Se você ainda não carregou as fixtures

```
python manage.py loaddata core
python manage.py loaddata propriedades
```
consulta às pesagens de uma Fazenda passando o **CNPJ**

`http://localhost:8000/api-cnpj_pesagens_list/61675372000102/`

Para fazer login e e acessar o sistema pela interface web, usuário proprietário de Fazenda:

`username: falmeidamelo@uol.com.br password: 1`

se não usou a mesma secretkey do exemplo de arquivo .env, terá de setar nova senha

Testes:

`python manage.py test`