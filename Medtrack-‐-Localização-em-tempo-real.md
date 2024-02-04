# Tecnometrics

### Medtrack - Localização em tempo real

##### Resumo


Documentação da integração com o Medtrack para monitorar a localização em tempo real de equipamentos. A gestão dos cadastros deve ser feita diretamente pelo site https://app.mtrack.com.br e a movimentação dos equipamentos pode ser monitorada pelas API's descritas nesse documento.

#### Autenticação

A autenticação é feita de modo implícito em cada requisição. Basta adicionar um header com um JWT assinado com uma chave privada RSA cuja a chave pública correspondente deve ser cadastrada previamente no sistema.
Para configurar a autenticação, cadastre a chave pública para o usuário que será utilizado na integração através site Medtrack. Basta adicionar o JSON da chave pública no cadastro do usuário.
Para montar o JWT deve ser utilizado o algorítmo de assinatura PS256 com uma chave de 2408 bits e o ``kid`` deve ser o hash SHA-256 da chave. O payload do deve conter as claims ``sub``, ``iat``, ``nbf``, ``exp`` onde o ``sub`` deve ser o login do usuário.

Para exemplo considere:

Login do usuário: "INTEGRADOR"

Chave privada no formato JWK:

```
{
    "p": "8BB-XoHLDR8EnUaN0YXQfeFUqAMbSsCNm6IzPiAkVqqMDURQZScZketwu7iGxpbxGRN-44yGRr2TnVLvVDxR2LGLaFl42E3CXTZ1a5BdMkf4luP2jgO0IGruGjKtEtd9yEKYCVZWI8V_yObL68dSzaRqzRGd_RT0ON1HqyjEB_U",
    "kty": "RSA",
    "q": "iRa2YR1rrE9Qks-_3xe6k_O-uU7YdF_2IQLD0IfwR2zHznay7gENYIdXcCrDzZxOesz6uQV924w4qrPWmP6eBWxDZI_Xa5tjJqUwbuQRFTvxounKAUb9ZdIJEmTsLg2lDbCbCyBH7YT28A-6zyu9VvyHmC0baxXf9jk4sUZHDqk",
    "d": "av3ek03e61j7x2Ch-VOgmZfDQnlr175AVR6QhhgWut1rDZXtSCB_L9sq-7KqzVludikS3GLGkC9dcSMctTmxZEgqg78fhEHcg2xqw5gGtoT2r2DjuBj4sd4k5J_1bzXk3tBzqvSdSooR7S8O0GaPV0TaMsDy-hBznF-f-SWGsxLFK5J1vd_khaO7iZtXNjy0BMzbnW6BEY9dHIQziWAQefVmbPFwL1C5gLpXon98b18Ct9PGcohBljabFVULwpP9QQ4qts2F3iXTmCVnNQTb9HIe2zIG13PX_-FxkHLnTSuJ5Q_IkoAZv1hJxCPu6w43GDNNmdeKS5lme-t88fKiAQ",
    "e": "AQAB",
    "use": "sig",
    "kid": "OlQxX9CL2STnBI2UKxswQ03gozQMedCCjbwLCMLf7hk",
    "qi": "S8i9379w_zLCIreFgM5egX56ar32hxLV2VkidY35BtvsBNaMZNa70dXYmyhZjCf0aQtmpMPVNL0rWjzVTorT9n9zLhPYJScN0KAWFGzzPxpuNqHjS3uLQAk0f9b4Q_spkgN_xpjuLi3cCw1T2J61bAQOlWFuA74hZ11SAwT590A",
    "dp": "EJ2ToYbqPuY-s4QGnNHeNFg8O8S7Rtk88-CuG0auPTFgsCpiRh4GrwrUqqmC6ovX9BxdU_KN-Kd2aBUta28hWxYux_IpYw8-vKTgS6maSbihhBATKJEpDnVYNYf8Yql3kzzIuRy4qZEp3wXaZ19MY99VZQwrGzEwFh96rmYL62E",
    "alg": "PS256",
    "dq": "Zzbpg_8BtY9WC-NNBCw6dvC69Yxunlgt2TbataPT_gLiAQoPt_Ck4Lul0rbwC1uXHxA76Zg_5VASzjtu5Gw4D78ukoVWXRd2NH-FEsi2L_Wc_drmE8YePU5BNE82H4p4bfE9GshoP2WwApjlPtwgx2CEusejcCHdKOZ2T8qo71k",
    "n": "gI4gEjtCulk_KCi-3S6bDw7t3_5qQ-79w1Faz-eBBxQUBunSoh7Sy1TomjwbVbQiURAwFi344T0d0LFKO7sX8ib4BU1J1acXOrD9v0fqI_NLt2sZuYuH5flZJrJmDPg1kKiZxhC1uguyws1Kt6IhLpQrhBHmS0L5YHAGbJ0ZRb0Zn8UWgkDfmvpnMdIWOg9vjvDWl5zt6WWK1jvYRrLjwGUOlMBTiS346dN5mMFMtD2ijXM4bDyzNxAF_6PDcBpyJyxZcCX4kd2U-GBjGiXRIjT2DhzvwjhknOgWOP_evu0GihyKTHRfPLsaHp3MhFvsoz-e56NF8EWWca0o1MumvQ"
}
```

Chave pública no formato JWK  (deve ser adicionada ao cadastro do usuário):

```
{
    "kty": "RSA",
    "e": "AQAB",
    "use": "sig",
    "kid": "OlQxX9CL2STnBI2UKxswQ03gozQMedCCjbwLCMLf7hk",
    "alg": "PS256",
    "n": "gI4gEjtCulk_KCi-3S6bDw7t3_5qQ-79w1Faz-eBBxQUBunSoh7Sy1TomjwbVbQiURAwFi344T0d0LFKO7sX8ib4BU1J1acXOrD9v0fqI_NLt2sZuYuH5flZJrJmDPg1kKiZxhC1uguyws1Kt6IhLpQrhBHmS0L5YHAGbJ0ZRb0Zn8UWgkDfmvpnMdIWOg9vjvDWl5zt6WWK1jvYRrLjwGUOlMBTiS346dN5mMFMtD2ijXM4bDyzNxAF_6PDcBpyJyxZcCX4kd2U-GBjGiXRIjT2DhzvwjhknOgWOP_evu0GihyKTHRfPLsaHp3MhFvsoz-e56NF8EWWca0o1MumvQ"
}
```

Header do JWT:

```
{
  "typ": "JWT",
  "kid": "OlQxX9CL2STnBI2UKxswQ03gozQMedCCjbwLCMLf7hk",
  "alg": "PS256"
}
```

Payload do JWT:

```
{
  "sub": "INTEGRADOR",
  "iat": 1516239000,
  "nbf": 1516239000,
  "exp": 1516239300
}
```

base64UrlEncode(header) + "." + base64UrlEncode(payload)

```
eyJraWQiOiJPbFF4WDlDTDJTVG5CSTJVS3hzd1EwM2dvelFNZWRDQ2pid0xDTUxmN2hrIiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJJTlRFR1JBRE9SIiwiaWF0IjoxNTE2MjM5MDAwLCJuYmYiOjE1MTYyMzkwMDAsImV4cCI6MTUxNjIzOTMwMH0
```

Assinatura gerada:

```
HXMZMIBPjjRHB7xaZoL0XRXqEsYYMKJh1mpajRKTpv6j9qb73ANja9zeyXu5Yy2q2sFqXZRiHZ9gXUu8BhLORlvY9bcnD-H_PHnv0Vx4ZwKTKpR9eN9SOAqxwwVPxkVQVRyjWUwdZ29s5ES6BH973qgl0rcoOnvCPiUvmK2wnyfXCasqlKzPO-lqp7VZjvNz3_-V6DyrdYQiQl3e6nOWBixiT0B86UpuChg6-b2lY09EBkDSgrmhRBdaQz-3dyrTAxhW9hb1ZuL4IkemrmktiFcBL77mSScBwqGx-QoFp9qQhvlw8WAA3dSOaHa5nDNGjc8XWuFh9hqJOy1HJXknEA
```

JWT gerado:

```
eyJraWQiOiJPbFF4WDlDTDJTVG5CSTJVS3hzd1EwM2dvelFNZWRDQ2pid0xDTUxmN2hrIiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJJTlRFR1JBRE9SIiwiaWF0IjoxNTE2MjM5MDAwLCJuYmYiOjE1MTYyMzkwMDAsImV4cCI6MTUxNjIzOTMwMH0.HXMZMIBPjjRHB7xaZoL0XRXqEsYYMKJh1mpajRKTpv6j9qb73ANja9zeyXu5Yy2q2sFqXZRiHZ9gXUu8BhLORlvY9bcnD-H_PHnv0Vx4ZwKTKpR9eN9SOAqxwwVPxkVQVRyjWUwdZ29s5ES6BH973qgl0rcoOnvCPiUvmK2wnyfXCasqlKzPO-lqp7VZjvNz3_-V6DyrdYQiQl3e6nOWBixiT0B86UpuChg6-b2lY09EBkDSgrmhRBdaQz-3dyrTAxhW9hb1ZuL4IkemrmktiFcBL77mSScBwqGx-QoFp9qQhvlw8WAA3dSOaHa5nDNGjc8XWuFh9hqJOy1HJXknEA
```

Exemplo de requisição usando ``curl``:

```
curl https://api.mtrack.com.br/local?id=123 -H "Authorization: JWT eyJraWQiOiJPbFF4WDlDTDJTVG5CSTJVS3hzd1EwM2dvelFNZWRDQ2pid0xDTUxmN2hrIiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJJTlRFR1JBRE9SIiwiaWF0IjoxNTE2MjM5MDAwLCJuYmYiOjE1MTYyMzkwMDAsImV4cCI6MTUxNjIzOTMwMH0.HXMZMIBPjjRHB7xaZoL0XRXqEsYYMKJh1mpajRKTpv6j9qb73ANja9zeyXu5Yy2q2sFqXZRiHZ9gXUu8BhLORlvY9bcnD-H_PHnv0Vx4ZwKTKpR9eN9SOAqxwwVPxkVQVRyjWUwdZ29s5ES6BH973qgl0rcoOnvCPiUvmK2wnyfXCasqlKzPO-lqp7VZjvNz3_-V6DyrdYQiQl3e6nOWBixiT0B86UpuChg6-b2lY09EBkDSgrmhRBdaQz-3dyrTAxhW9hb1ZuL4IkemrmktiFcBL77mSScBwqGx-QoFp9qQhvlw8WAA3dSOaHa5nDNGjc8XWuFh9hqJOy1HJXknEA"
```

Ferramentas utilizadas para esse exemplo e que podem ser úteis na implementação do consumo da API: https://mkjwk.org e https://jwt.io

#### Estrutura da API

Requisições:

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

O parâmetro ``orderBy`` pode ser utilizado para ordenação dos resultados. Cada objeto tem sua prórpia lista de propriedades que podem ser utilizadas para ordenação. 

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

Respotas:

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

### Endpoints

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


>``/area``

Utilizado para consultar as áreas cadastradas. As áreas são vinculados aos locais.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, nome |
| query | id, searchable (nome), local (id do local) |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| nome | string(100) | Sim |
| local | LocalSimples | Sim |


>``/equipamento``

Utilizado para consultar os equipamentos cadastrados.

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


>``/alteracaodelocal``

Utilizado para consultar as alterações de local ocorridas no sistema. Sempre que um equipamento mudar de local, tal mudança será listada nesse endpoint.
A orientação é que esse endpoint seja consultado em curtos intervalos de tempo, a cada 30 segundos por exemplo, filtrando pela data inicial de no máximo 60 segundos atrás. Esse endpoint também pode ser utilizado para verificar o histórico de alteração de local de determinado equipamento, nesse caso aumentando o intervalo entre a data inicial e final, ou ainda removendo esses filtros de dados e deixando somente o filtro por equipamento.
Para não onerar o sistema, Se não for informado o equipamento, o intervalo máximo entre data inicial e final é de 5 minutos.
Se a nada final não for informada, será considerada a data corrente.

Query String:

| Parâmetro | Opções |
| ----- | ----- |
| orderBy | id, data, predio, local, equipamento  |
| query | id, dataInicial (yyyy-MM-dd hh:mm), dataFinal (yyyy-MM-dd hh:mm), predio (id do prédio), local (id do local), local (id do equipamento) |

Estrutura do objeto:

| Nome | Tipo | Obrigatório |
| ----- | ----- | ----- | 
| id | long | Sim |
| data | date | Sim |
| idDoEquipamento | long | Sim | 
| idDoLocalAtual | long | Sim | 
| idDoLocalAnterior | long | Não |

#### Tipos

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
| Mac | string(12) | Sim |
| temperatura | float | Não |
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
