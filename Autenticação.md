# Tecnometrics

#### Autenticação

A autenticação é feita de modo implícito em cada requisição. Basta adicionar um header com um JWT assinado com uma chave privada RSA cuja a chave pública correspondente deve ser cadastrada previamente no sistema.
Para configurar a autenticação, cadastre a chave pública para o usuário que será utilizado na integração através site Medtrack ou SenseTrack. Basta adicionar a chave pública no formato JWK ou PEM ou ainda ainda o PEM no formato X.509 no cadastro do usuário.
Para montar o JWT deve ser utilizado o algoritmo de assinatura PS256 com uma chave de 2408 bits e o ``kid`` deve ser o hash SHA-256 da chave. O payload do deve conter as claims ``iss``, ``sub``, ``iat``, ``nbf``, ``exp`` onde:
- ``iss`` deve ser o CNPJ da empresa.
- ``sub`` deve ser o login do usuário.
- ``iat`` deve ser a data de emissão do token.
- ``nbf`` deve ser a data de início da validade do token.
- ``exp`` deve ser a data de validade do token não superior a 24 horas.

Para exemplo considere:

CNPJ da empresa: "75.334.941/0001-60"

Login do usuário: "INTEGRADOR"

Exemplo de chave privada no formato JWK:

```
{
    "p": "6AbZhgFJ75z_LhqSdAqdbBzCJc41e1nh9uRa-LXCJ1DzL3Gaj76UVRxBiQ9abHuu1ZoCuBD-d0ZBJTNBvEB1jox3n2QKugfneMbuePp-0h2tfHJRUcJ_-QvHaCwg_ICKCfYjPgdr6fQsoEMyaBYf8o8xsUjmV0Wru0V5rGN9K8E",
    "kty": "RSA",
    "q": "nHdg8QzJYppw1BRL_y82YLbQEA9gS8YUWSw3CSM5H8PBS7WVrZhTYd3Plb1yITt21b2OIYowicMH0tDkqL7nIo-iVmQfgkKtrsRTDBI5GeXKM_oPStu2GiuPUJI4C55E6uFJt-rNG5Qbyma-HPXu1IrgFTuqcUBi-_2LOmbASPs",
    "d": "UT4j1rJK1iCYlif2s_4bXuvFoqRDS67IPYu27vGQMUG0E2G9m-2FC1KjRu5W_HmQgU0gY4kbYqkTWhi5lGnoenALosADn0xjUmMiicvXfytpDeXJpMbJ2V2Iwkrb9P2RF2dJETWGiyXym2shg2RL3bTSt8553hWikDQbDzBE9cf8k9C1WjEm-WPGdPlKgtWTfiAV9xfGTCNRmphSElhIcCS4IkpBmhet5UZMa3sVOfUKTD-k-aY_JUNCuA0eujdSIfv744pfXJeIZTauRgdVwoavinIQrRAA2msFE3CNdFzNHFmpb8RaHC2U68HzNnDNGrTTbRQSzpJilp0Vj951gQ",
    "e": "AQAB",
    "use": "sig",
    "kid": "qhGRY9z_EuB_ga-sy5vdONCtFKD1hYrnZ0AEqFwg_24",
    "qi": "P2PYc9qqFUM0w1D_berPQV7jc9TxA5U5Wwir3Q4B0W3hGeCBGxSqt-mmnkGsyhfv5JqIAHWrgHDiAxGHbe2EryH0q9zYflmXt-x_K9DXKsxqi06G3j2GgHSl6QhdUkh4MwulYBkhKOelPX-xd3I9El1NQWkhZzMrWRjZahq2Wfw",
    "dp": "UKoQ9YV9LtBl5qFWSQFnuS5GUN5fuYKGDE9XUR_fX8vEv7m_Ajo_V1d7cSrlRNG69oeUaml-DflerJAlSk0ekXBEJiWhlQsqbdK7FVQAwwuORLV5j_MOioaNzKmKzj3hv5TSq73oxm0dFppF6-nFMY6WuAugCLcv_OsqYcQ0wAE",
    "alg": "PS256",
    "dq": "KZd-OHVqrwBYz7dZgEr_jHPsGOjNczcDP7UGKDKpw6zYnBR35j5go9o_jRFf3j-dVjHeL0I5ptUmJj8LGWQtsr01rPtOeOTaoGNlpAbQEPdJacml-QMwhAJiRUupBEWdEkayvuX2gcc8H_BxxucFBpCoAlzq8NHpvgxmzy5zHLM",
    "n": "jdBfmdGvh_ap3gG83WpUdfQ1M1zqQWdHcILyCI3DmAR0aZ34eFqcU4m0EQCwJ38VMOETeKZPIj0e-IHLYfin35olXudy_TKarQBvlYLxtWJ7HB5MV_YeEhCVWdS3zEyLfEv2DGLrvzNSMUg_iceiIwLDrmCTJY9EgRQWy9PDP2dhnztWxo2SJn3si9uTdS0QKC3IFRX0UTIhKqaJEAsRWqgrNNd50KMwW_KSSH1h1PkXf7LzZwtO0XVC9dY94dTgd1qecNCuTY_EjS3kg2e2836vdL2xFoVtkh6DcJSXKG5ZOWmaxbeQpY1ymlTFjXj_83S0rFdX9jISH_oKdsguOw"
}
```

A chave pública pode ser adicionada no sistema no formato JWK, X.509 PEM ou ainda 
Chave pública no formato PEM. A deve ser adicionada ao cadastro do usuário.

Exemplo de chave pública JWK:

```
{
    "kty": "RSA",
    "e": "AQAB",
    "use": "sig",
    "kid": "qhGRY9z_EuB_ga-sy5vdONCtFKD1hYrnZ0AEqFwg_24",
    "alg": "PS256",
    "n": "jdBfmdGvh_ap3gG83WpUdfQ1M1zqQWdHcILyCI3DmAR0aZ34eFqcU4m0EQCwJ38VMOETeKZPIj0e-IHLYfin35olXudy_TKarQBvlYLxtWJ7HB5MV_YeEhCVWdS3zEyLfEv2DGLrvzNSMUg_iceiIwLDrmCTJY9EgRQWy9PDP2dhnztWxo2SJn3si9uTdS0QKC3IFRX0UTIhKqaJEAsRWqgrNNd50KMwW_KSSH1h1PkXf7LzZwtO0XVC9dY94dTgd1qecNCuTY_EjS3kg2e2836vdL2xFoVtkh6DcJSXKG5ZOWmaxbeQpY1ymlTFjXj_83S0rFdX9jISH_oKdsguOw"
}
```

Header do JWT:

```
{
  "kid": "qhGRY9z_EuB_ga-sy5vdONCtFKD1hYrnZ0AEqFwg_24",
  "alg": "PS256",
  "typ": "JWT"
}
```

Payload do JWT:

```
{
  "iss": "75.334.941/0001-60",
  "sub": "INTEGRADOR",
  "iat": 1739043899,
  "nbf": 1739043899,
  "exp": 1739221558
}
```

base64UrlEncode(header) + "." + base64UrlEncode(payload)

```
eyJraWQiOiJxaEdSWTl6X0V1Ql9nYS1zeTV2ZE9OQ3RGS0QxaFlyblowQUVxRndnXzI0IiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiI3NS4zMzQuOTQxLzAwMDEtNjAiLCJzdWIiOiJJTlRFR1JBRE9SIiwiaWF0IjoxNzM5MDQzODk5LCJuYmYiOjE3MzkwNDM4OTksImV4cCI6MTczOTIyMTU1OH0
```

Assinatura gerada:

```
fGeBg-EZp1XLjIvcUdCCdHXZnzLmkURA3CrioUE8zoA0aGym9tIMDPfUf_aeP7RSY4e4kRxu8M-gEA9HgWkUVMIP80DmExaRRe8LOv2cnJ3LAodFQqMbUjn9bHUFyafIGi-jwdNJ9cfX_PW8EcKz2QVjiyiO0FKncTLLl1y4I0GtyhEw01JfryFArRLRJvyslHsenz4I2I13cO2LvPHtSny0Wql6CIQVUl-GazFgcXlA5F8_2DmGzXyWEKzgQ8-tbPg5X6B4pG8-h_9Uxu3QbO2IkIviwol71qj3vUyc-Hs4xl11B9FTBNYW4PIVOpXYqL3i7JliumQQJ7souwp-XA
```

JWT gerado:

```
eyJraWQiOiJxaEdSWTl6X0V1Ql9nYS1zeTV2ZE9OQ3RGS0QxaFlyblowQUVxRndnXzI0IiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiI3NS4zMzQuOTQxLzAwMDEtNjAiLCJzdWIiOiJJTlRFR1JBRE9SIiwiaWF0IjoxNzM5MDQzODk5LCJuYmYiOjE3MzkwNDM4OTksImV4cCI6MTczOTIyMTU1OH0.fGeBg-EZp1XLjIvcUdCCdHXZnzLmkURA3CrioUE8zoA0aGym9tIMDPfUf_aeP7RSY4e4kRxu8M-gEA9HgWkUVMIP80DmExaRRe8LOv2cnJ3LAodFQqMbUjn9bHUFyafIGi-jwdNJ9cfX_PW8EcKz2QVjiyiO0FKncTLLl1y4I0GtyhEw01JfryFArRLRJvyslHsenz4I2I13cO2LvPHtSny0Wql6CIQVUl-GazFgcXlA5F8_2DmGzXyWEKzgQ8-tbPg5X6B4pG8-h_9Uxu3QbO2IkIviwol71qj3vUyc-Hs4xl11B9FTBNYW4PIVOpXYqL3i7JliumQQJ7souwp-XA
```

Exemplo de requisição usando ``curl``:

```
curl https://api.mtrack.com.br/local?id=1 -k -H "Authorization: eyJraWQiOiJxaEdSWTl6X0V1Ql9nYS1zeTV2ZE9OQ3RGS0QxaFlyblowQUVxRndnXzI0IiwiYWxnIjoiUFMyNTYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiI3NS4zMzQuOTQxLzAwMDEtNjAiLCJzdWIiOiJhbmEiLCJpYXQiOjE3MzkwNDM4OTksIm5iZiI6MTczOTA0Mzg5OSwiZXhwIjoxNzM5MjIxNTU4fQ.dhc-59SslISvL99nl5T1ovC6dnsUQKyfOxvbNEMIG6daLb0AMTHnG2UTrI4tSeOfs49G5_Rdw_JciRNYrjdb22XEcwoN3vVkisNNuW5ZWOjj0jm5G9zbxQ2EEvVh32Frgi-3rvpFru-eiXNZMNL9yTM5F8x4O4n5hU2I6Z7TjSu6d_CgFwzdALIO2f25PhCSBGHZ0xZYHav5YgeHfcy79xPkHM0_Vaicab9x9gmK6zoaRPO8u-diLEdu_L9asgsuFT17wjMdCbeO2f0sN43xgmGRFfgDBUr_77Jq-g7E4viRvEJXo4E5sOR3Oepr3je7zEMivQ1sfifsGafG8rgESw"
```

Ferramentas utilizadas para esse exemplo e que podem ser úteis na implementação do consumo da API: https://mkjwk.org e https://jwt.io

