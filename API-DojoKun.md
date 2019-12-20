<table align="center"><tr><td align="center" width="9999">
<img src="https://cdn.shopify.com/s/files/1/0706/8331/products/Black-Mage-Academy-Collection-Black.jpg?v=1552954834" align="center"  alt="Project icon" width="300">

# Padrões de desenvolvimento da API

> Quando tudo parecer perdido, procure o que reflete o que são e aquilo que mais desejam.  ~Mestre dos Magos

</td></tr></table>


Descrevo aqui o [dojokun](https://en.wikipedia.org/wiki/D%C5%8Dj%C5%8D_kun) que deve servir de base para todo e qualquer desenvolvedor que atuará no *backend* contribuindo para o desenvolvimento da API e serviços.

Nesta seção apresentarei alguns requisitos para o desenvolvimento, princípios básicos para coding-style e sugestões para deixar um código limpo e legível para que outros programadores possam dar manutenção sem ter a dificuldade de resolver o ~~enigma~~ código deixado por desenvolvedores anteriores.

## Python

A principal linguagem de programação utilizada para o desenvolvimento será [Python](https://www.python.org/) 3 logo espera-se que você, novo desenvolvedor que está a ler esta página neste momento, possua alguma prática e conhecimento desta maravilhosa e poderosa linguagem de programação.

A maioria dos frameworks utilizados como engine para o núcleo da plataforma são baseados em Python, como o servidor *Django* para disponibilização da nossa API WEB, o framework *Graphene* permite a implementação de um servidor *GraphQl*, permitindo requisições eficientes e trafego mínimo de dados para o client. Python também é uma linguagem muito prática e possui uma curva de aprendizado muito alta e rápida.

Estas são algumas das justificativas sobre a importância do Python para nosso sistema, logo se você ainda não possui muita prática com Python, aqui estão alguns bons guias para praticar e estudar:

* Python
    - [Algoritmos e lógica de programação com Python](https://brunolcarli.github.io/alpp/)
    - [Python pra zumbis](https://www.youtube.com/channel/UCripRddD4BnaMcU833ExuwA)
    - [Introdução à ciência da computação com python](https://www.coursera.org/learn/ciencia-computacao-python-conceitos)
    - [The python tutorial](https://docs.python.org/3/tutorial/)
* Django
    - [Django Girls](https://tutorial.djangogirls.org/en/)
    - [Django tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/)
* Graphql Python
    - [How to GraphqQl with Python](https://www.howtographql.com/graphql-python/0-introduction/)



## Nunca Esqueça

* De usar ambientes virtuais.
* Aliás, saiba usar ambientes virtuais, especialmente o [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)
* Sempre, instale os requirements, sempre.
* `git pull`
* Aliás, saiba o básico de git.

## Código Limpo

Manter um código bonito e padronizado é mais facilmente compreendido, então é importante manter uma organização no código.

Vou deixar algumas definições que devem ser seguidas ao desenvolver módulos Python neste projeto:

* Nomes de módulos devem ser declarados em inglês no formato *snake_case*.
    - *Ex.*: `request_tools.py`, `core_resolvers.py`
* Nomes de classes devem ser declarados em inglês no formato *PascalCase*.
    - *Ex.*:

```python
class SpamFilter(object):
    # code ...

class ChatBotResponse(object):
    # code ...
```

* Demais variáveis, funções e métodos devem ser declaradas em inglês no formato snake_case.
    - *Ex.*:

```python

def parse_response(data):
    """
    example function
    """
    request_response = data.get('response')
    return request_response.decode('UTF-8')

# example of variables
token = info.context.get_token()
user_id =  get_user_id(token)
```

* Constantes devem ser declaradas em inglês em formato UPPER_CASE:
    - *Ex.:*

```python
class Settings:
    """
    Example class
    """
    MAX_THREADS = 100
    DOUBLE_STEP_VALIDATION = False
    HOST = 'localhost'
    PORT = 5001

# example variables
PORTS = (9000, 8888, 5001)
SERVICE = 'super_bot'
```

* Demais convenções estabelecidas pela [PEP8](https://www.python.org/dev/peps/pep-0008/)


## Git

Git é uma ferramenta essencial para o versionamento do projeto. Estamos a utilizar o *Gitlab* como repositório da plataforma, é nosso dever comod esenvolvedor zelar por este espaço mantendo-o bem organizado, por tanto um conhecimento mínimio do manuseio do git é muito importante.

Nunca commite diretamente na master. Jamais faça `push` diretamente na master. Em hipótese alguma faça `merge` na master sem autorização.

Tutoriais de `git`:

* [Learn git branching](https://learngitbranching.js.org/)
* [Git school](http://git-school.github.io/visualizing-git/)
 * [mais...](https://try.github.io/)

## Publicando no GitLab

#### Branching

Sempre que for realizar uma alteração em alguma parte do código, faça em uma branch separada. As branchs padrões no repositório serão sempre a **master** e a **develop**. A Master conterá a versão estável que estará em produção, a develop conterá as últimas atualizações dos desenvolvedores. A partir da develop crie uma nova branch contendo a identificação da tarefa a qual esta a trabalhar e um nome intuitivo e claro para com a qual a alteração é designada.

Ex.:

```
git checkout -b issue#23/fix_spam_filter
```

### Commits

Sempre que realizar uma modificação no código, por menor que seja, faça um *commit* da alteração, e como mensagem uma breve e objetiva descrição da alteração realizada.

A mensagem, deve iniciar por um identificador do tipo de alteração:

* **ADD**: Quando adicionar uma nova funcionalidade.
* **CHANGE**: Quando modificar uma funcionalidade.
* **FIX**: Quando corrigir uma funcionalidade.
* **REMOVE**: Quando remover uma funcionalidade.

EX:
```
git commit -m "ADD user authorization function"
```

### Merge Request

Ao subir uma nova branch para o repositório no GitLab, confira se todas as alterações estão de fato como você as realizou, confira seus commits, _confira se a branch alvo é a **develop**_ e então abra um **Merge Request** mas **Não faça Merge**.

Repito, **Não faça** ~~merda~~ **merge**

Espere que a solicitação seja validada pelo review de um responsável, pois somente o responsável poderá fazer o merge.

# Referências

CARLI, Bruno L. **Algoritmos e lógica de programação com python**. Curitiba, PR. 2017. Disponível em: https://brunolcarli.github.io/alpp/

Coursera. **Introdução à ciência da computação com python**. Disponível em: https://www.coursera.org/learn/ciencia-computacao-python-conceitos

Django Girls. **Django girls tutorial**. Disponível em: https://tutorial.djangogirls.org/en/

Django Project. **Django tutorial**. Disponível em: https://docs.djangoproject.com/en/2.2/intro/tutorial01/

How to Graphql. **graphql-python tutorial**. Disponível em: https://www.howtographql.com/graphql-python/0-introduction/

Learn Git Branching. Disponível em: https://learngitbranching.js.org/

MASANORI, Fernando A. **Python para zumbis**. Disponível em: https://www.youtube.com/channel/UCripRddD4BnaMcU833ExuwA

Python Org. **Python**. Disponível em: https://www.python.org/

Python Org. **The python tutorial**. Disponível em: https://docs.python.org/3/tutorial/

Python Org. **PEP 8 - Style guide for python code**. Disponível em: https://www.python.org/dev/peps/pep-0008/

Wikipedia. **Dojo Kun**. Disponível em: https://en.wikipedia.org/wiki/D%C5%8Dj%C5%8D_kun
