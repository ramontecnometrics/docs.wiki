# Tecnométrics

### Sensetrack - Monitoramento de Grandezas

#### Resumo


Documentação da integração com o SenseTrack para monitorar grandezas em tempo real. A gestão dos cadastros deve ser feita diretamente pelo site https://app.sensetrack.com.br e a alteração das grandezas pode ser monitorada pela API descrita nesse documento.

#### Estrutura da API

##### Requisições

As consultas são realizadas utilizando o padrão Query String. Os parâmetros possíveis são:

``id``

Localiza um objeto pelo seu identificador único.

``query``

Uma query string que permite listar objetos com base em uma propriedade. Cada objeto possui sua própria lista de propriedades que podem ser utilizadas para localização. Por ser uma query string dentro de outra query string, o valor da query deve ser convertido para o formato URL-encoded.

Exemplo:

Listar os objetos que a propriedade ``situacao`` seja igual à 1:

```
?query=situacao%3D1
```

Também é possível listar objetos por uma consulta aproximada utilizando a propriedade ``searchable``, que está disponível para pesquisa em todos os objetos. A pesquisa é realizada em propriedades que descrevem o objeto, sendo que cada objeto tem sua própria lista de propriedades pesquisáveis. O texto da busca deve ser passado em letras maísculas, sem acento e os caracteres ```@,.;'\\/-_+``` devem ser removidos. Por exemplo:

Listar os objetos que contenham a palavra "manutenção" em alguma de suas propriedades de descritivas usando o parâmetro ``searchabe``.

```
?query=searchable%3DMANUTENCAO
```

``pageSize``

O parâmetro ``pageSise`` pode ser utilizado para limitar a quantidade de objetos retornados.

Exemplo: 

```
?pagesize=20
```

``skip``

O parâmetro ``skip`` pode ser utilizado para avançar na lista de objetos retornados. Pode ser utilizado em combinação com o parâmetro ``pageSize`` para paginação dos resultados.

Exemplo: 

Lista os primeiros 20 objetos da consulta.

```
?pagesize=20
```

Lista 20 objetos da consulta a partir posição 21.

```
?pagesize=20&skip=20
```

``orderBy``

O parâmetro ``orderBy`` pode ser utilizado para ordenação dos resultados. Cada objeto tem sua própria lista de propriedades que podem ser utilizadas para ordenação.

Exemplos:

```
?orderby=nome
```

Para ordenar por mais de uma propriedade basta separá-las por vírgula.

```
?orderby=situacao, nome
```

Para ordenar de forma descendente basta adicionar a palavra ``desc`` após o nome da propriedade.

```
?orderby=nome desc
```

##### Respostas

Todas as respostas da API são retornadas no formato a seguir:

```
{
   "pageSize":0,
   "count":0,
   "items":[]
}
```


``pageSize``

Tamanho da página. Será o tamanho informado na Query String da consulta ou menor caso a consulta retorne um número menor de objetos do que o número informado.

``count``

Número total de objetos que a consulta filtrou.

``items``

Lista de objetos retornados.

Exemplo:

Resposta de uma consulta que retornou apenas 3 objetos.

```
{
   "pageSize": 3,
   "count": 3,
   "items":[ {...}, {...}, {...} ]
}
```

Resposta de uma consulta que retornou 60 objetos sem ``pageSize`` ou ``skip``.

```
{
   "pageSize": 3,
   "count": 3,
   "items":[ {...}, {...}, {...} ]
}
```

Resposta de uma consulta que retornou 60 objetos com ``pageSize=20`` sem ``skip``.

```
{
   "pageSize": 20,
   "count": 60,
   "items":[ { objeto1 } ... { objeto20 } ]
}
```

Resposta de uma consulta que retornou 60 objetos com ``pageSize=20`` e ``skip=20``.

```
{
   "pageSize": 20,
   "count": 60,
   "items":[ { objeto21 } ... { objeto40 } ]
}
```

#### Endpoints

O endereço da API é ``https://api.mtrack.com.br``. Exemplo de requisição com curl:

```
curl https://api.mtrack.com.br/local?id=1 -k -H "Authorization: eyJraW..."
```

> ``/predio``

Utilizado para consultar os prédios cadastrados.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, nome |
| query | id, searchable (nome) |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(100) | Sim |
| situacao | SituacaoDePredio | Sim |

>``/local``

Utilizado para consultar os locais cadastrados. Os locais são vinculados aos prédios.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, nome, descricao, andar, predio |
| query | id, searchable (nome, descricao), predio (id do prédio) |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long |  |
| nome | string(100) | Sim |
| descricao | string(100) | Sim |
| cor | string(50) | Não |
| andar | integer | Não |
| situacao | SituacaoDeLocal | Sim |
| cor | string(50) | Não |
| predio | PredioSimples | Não |

>``/monitorado``

Utilizado para consultar os monitorados cadastrados.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, nome, numeroDeSerie, patrimonio, local, umidade, temperatura, bateria, dataDaUltimaAtualizacao  |
| query | id, searchable (nome, numeroDeSerie, patrimonio), predio (id do prédio), local (id do local) |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(200) | Sim | 
| numeroDeSerie | string(50) | Sim | 
| patrimonio | string(50) | Sim | 
| situacao | SituacaoDeMonitorado | Sim | 
| tag | TagSimples | Não | 
| local | LocalSimples | Não | 
| dataDaUltimaAtualizacao | date | Não |
| temperatura | float | Não |

Observação: o objeto possui outras propriedades que não se apliccam ao contexto.


>``/alteracaodegrandeza``

Utilizado para consultar as alterações de grandeza ocorridas no sistema. Sempre que o monitoramento identificar uma alteração de uma grandeza, tal mudança será listada nesse endpoint.
A orientação é que esse endpoint seja consultado em curtos intervalos de tempo, a cada 30 segundos por exemplo, filtrando pela data inicial de no máximo 60 segundos atrás. Esse endpoint também pode ser utilizado para verificar o histórico de alteração de determinado monitorado, nesse caso aumentando o intervalo entre a data inicial e final, ou ainda removendo esses filtros e deixando somente o filtro por monitorado.
Para não onerar o sistema, se não for informado o monitorado, o intervalo máximo entre data inicial e final é de 5 minutos.
Se a nada final não for informada, será considerada a data corrente.
O uso da paginação também tem um controle especial nesse método. O parâmetro `pageSize` deve ser de no máximo 500 registros, se não for informado será considerado padrão de 500 registros por página.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, data, predio, local, monitorado |
| query | id, grandeza (id da grandeza), dataInicial (yyyy-MM-dd HH:mm:ss), dataFinal (yyyy-MM-dd HH:mm:ss), monitorado (id do monitorado), numeroDeSerie, patrimonio |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| monitorado | string | Sim |
| numeroDeSerie | string | Não |
| patrimonio | string | Não |
| valor | float | Sim | 
| data | date | Sim |

#### Domínio

PredioSimples

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(100) | Sim |

LocalSimples

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(100) | Sim |

TagSimples

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(100) | Sim |
| mac | string(12) | Sim |
| temperatura | float | Não |
| umidade | float | Não |
| bateria | integer | Não |

SituacaoDePredio

| Código | Descrição  |
| ----- | -----  | 
| 0 | Não Informado |
| 1 | Ativo |
| 2 | Inativo |
| 3 | Excluído |

SituacaoDeLocal

| Código | Descrição  |
| ----- | -----  | 
| 0 | Não Informado |
| 1 | Ativo |
| 2 | Inativo |
| 3 | Excluído |

SituacaoDeMonitorado

| Código | Descrição  |
| ----- | -----  | 
| 0 | Não Informado |
| 1 | Ativo |
| 2 | Inativo |
| 3 | Excluído |

Grandeza

| Código | Grandeza  |
| ----- | -----  | 
| 0 | Não Informado |
| 1 | Temperatura |
| 2 | Umidade |
| 3 | Bateria |
| 4 | Aberto/Fechado |
