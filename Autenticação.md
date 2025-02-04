# Tecnométrics

#### Autenticação

A autenticação é feita de modo implícito em cada requisição. Basta adicionar um header com um JWT assinado com uma chave privada RSA cuja a chave pública correspondente deve ser cadastrada previamente no sistema.
Para configurar a autenticação, cadastre a chave pública para o usuário que será utilizado na integração através site Medtrack ou SenseTrack. Basta adicionar o JSON da chave pública no cadastro do usuário.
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

