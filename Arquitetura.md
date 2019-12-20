# Introdução

De uma forma geral o sistema será uma plataforma web que receberá requisições http entre um cliente e um servidor.

No caso, os clients são interfaces que enviam requisições ao servidor, esta é a camada de usuário, sendo elas aplicações móveis em smartphones, aplicações Desktop, um website, etc.

O servidor disponibilizará uma [API](https://pt.wikipedia.org/wiki/Interface_de_programa%C3%A7%C3%A3o_de_aplica%C3%A7%C3%B5es) (Application Programming Interface) que fará a validação dos das requisições recebidas e processará a informação nos serviços e aplicações no backend.

Todo acesso ao sistema deve passar pela API, ela é responsável por verificar se a requisição é válida, se o usuário está autenticado, sendo esta a camada de servidor.

Uma representação da arquitetura proposta:

![](https://i.ibb.co/3TG5966/system-interaction.png)


# Arquitetura de Portais

Os portais serão locais reservados e comunitários onde haverão tópicos populares sérios, que respeitem as regras, leis oficiais do estado representado e padrões do portal. No portão poderão haver notícias relacionadas ao escopo do portal, que poderão ser indicadas como úteis, neutro ou inútil, assim como sugerir notícias semelhantes.

os tópicos haverão artigos, publicados segundo um tema definido pelo tópico em questão, dos quais os usuários poderão votar como útil, neutro ou inútil, realizar perguntas a respeito aos peritos. Ambas disponibilizarão um meio de sugerir um link com a notícia ou artigo de outra fonte.

As notícias e artigos poderão ser reportadas caso o acesso esteja inválido, possuam conteúdo incorreto, pertençam à outro autor cujo não tenha sido referenciado ou esteja a ferir uma regra do portal ou lei local.

Cada portal possuirá um chat para que os usuários possam interagir.

![](https://i.ibb.co/QQTDDCv/Portals-architecture.png)

# Queries e Mutations

O servidor disponibilizará uma API [GraphQL](https://graphql.org/) que receberá requisições do tipo **POST**.

As requisições poderão conter dois tipos de estruturas de dados: *mutation* e *query*.

As queries são utilizadas para solicitar dados do servidor e as mutations são utilizadas quando precisamos enviar dados ao servidor para alterar, inserir ou deletar dados e informações armazenadas.

Atualmente contamos com as seguintes query e mutation:

Endpoints atuais

queries_and_mutations

Endpoints previstos
A versão final pretende disponibilizar as seguintes queries e mutations:


Possíveis queries previstas:

![](https://i.ibb.co/RH20JcS/query.png)

Possível representação do sistema como todo:

![](https://i.ibb.co/VxgwJrs/API-System.png)

# Data Model

Representação atual do desenvolvimento

![](https://i.ibb.co/C6mnBjQ/data-Modelv03.png)