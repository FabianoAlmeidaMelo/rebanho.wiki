O código deve rodar no Mac e Linux;

Registre tudo:
- testes que forem executados,
- ideias que gostaria de implementar se tivesse tempo (explique como você as resolveria, se houvesse tempo), -
- decisões que foram tomadas e os seus porquês,
- arquiteturas que foram testadas e os motivos de terem sido modificadas ou abandonadas; 
-Documente as:
    - dependências necessárias,
    - instruções de compilação,
    - instalação, e
    - execução. Por exemplo: 
```
git clone .../repositorio.git 
cd repositorio 
./configure 
make
```
## O Problema 

Você deve desenvolver:

- um sistema para cadastro de pesagens de animais,
- em versão Web com HTML/CSS/Javascript e com o backend usando Python/Django Rest Framework.

O cadastro de pesagens, consiste em:

- Tela administrativa (admin) 
- e backend com acesso restrito a fazenda para:
    - cadastro,
    - edição,
    - exclusão dos animais com os pesos. 

- Consulta das pesagens dos animais de uma fazenda, por API REST,
    - passando o CNPJ da Fazenda. 
- Consulta anônima das pesagens do animal, por API REST,
    - passando o brinco do animal e um TOKEN de acesso da fazenda. 

O que será avaliado na sua solução? 

Seu código será observado por uma equipe de desenvolvedores que avaliará:
- a simplicidade e clareza da solução,
- a arquitetura,
- documentação,
- estilo de código,
- testes unitários,
- testes funcionais,
- nível de automação dos testes,
- o design da interface,
- implementação do código, e
- a organização geral projeto.
