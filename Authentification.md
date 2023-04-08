Le token (`BEARER`) et le refresh token (`refresh_token`) sont stockés dans un cookie (Secure, HttpOnly).

**Durée de validité**

| Type | Durée |
| :------ | :------ |
| `token` | 1 heure |
| `refresh_token` | 30 jours |

## [POST] /api/login 

**Obtenir un jeton JWT**

```bash
curl -X POST -H "Content-Type: application/json" https://api.lebusmagique.fr/api/login -d '{"username":"hello@johndoe.ext", "password":"123@!azerty"}'
```

| Paramètre  | Type | Description  |
| :--------- | :------- | :------------------------- |
| `username` | `string` | **Requis**. Adresse e-mail de l'utilisateur. |
| `password` | `string` | **Requis**. Mot de passe de l'utilisateur. |

## [POST] /api/login/refresh

**Rafraîchir le jeton JWT**

```bash
curl -X POST https://api.lebusmagique.fr/api/login/refresh
```