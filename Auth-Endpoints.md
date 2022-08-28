# Auth Endpoint
Ini adalah auth endpoint untuk Antree Order API.

## Table of Content
1. [Register](#post-register)
1. [Login](#post-login)

## `POST` Register

Endpoint : `api/auth/register` 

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
    "data" : {
         "id" : "",
         "name" : "",
         "username" : "",
         "createdAt" : date,
         "updatedAt" : date
     }
}
```
***
### `POST` Login

Endpoint : `api/auth/login` 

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