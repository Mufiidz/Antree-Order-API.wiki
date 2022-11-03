Ini adalah auth endpoint untuk Antree Order API.

# Table of Content
1. [Register User](#post-register-user)
2. [Login User](#post-login-user)
3. [Register Merchant](#post-register-merchant)
4. [Login Merchant](#post-login-merchant)

## `POST` Register User

Endpoint : `auth/user/register` 

Header :

- Content-Type: application/json

Body :

```json
{
    "name" : "",
    "username" : "",
    "password" : ""
}
```

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data" : "Berhasil menambahkan {name}"
}
```
***
## `POST` Login User

Endpoint : `auth/user/login` 

Header :

- Content-Type: application/json

Body :

```json
{
    "username": "",
    "password": ""
}
```

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data" : {
         "id" : "",
         "name" : "",
         "username" : "",
	 "token" : ""
         "createdAt" : date,
         "updatedAt" : date
     }
}
```

## `POST` Register Merchant

Endpoint : `auth/merchant/register` 

Header :

- Content-Type: application/json

Body :

```json
{
    "name" : "",
    "username" : "",
    "description" : "",
    "password" : ""
}
```

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data" : "Berhasil menambahkan {name}"
}
```
***
## `POST` Login Merchant

Endpoint : `auth/merchant/login` 

Header :

- Content-Type: application/json

Body :

```json
{
    "username": "",
    "password": ""
}
```

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data" : {
         "id" : "",
         "name" : "",
         "username" : "",
         "description" : "",
	 "token" : ""
         "createdAt" : date,
         "updatedAt" : date
     }
}
```