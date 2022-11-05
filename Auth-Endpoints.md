Ini adalah auth endpoint untuk AntreeOrder API.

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
| Fields   | Tipe Data | Status   | Description   |
| -------- | --------- | -------- | ------------- |
| name     | String    | required |
| username | String    | required |
| password | String    | required |

<details>
  <summary>Example</summary>

```json
{
    "name" : "",
    "username" : "",
    "password" : ""
}
```
</details>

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
| Fields   | Tipe Data | Status   | Description   |
| -------- | --------- | -------- | ------------- |
| username | String    | required |
| password | String    | required |

<details>
  <summary>Example</summary>

```json
{
    "username" : "",
    "password" : ""
}
```
</details>

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data" : {
         "id" : "",
         "name" : "",
         "username" : "",
         "token" : "",
         "createdAt" : "date",
         "updatedAt" : "date"
     }
}
```

## `POST` Register Merchant

Endpoint : `auth/merchant/register` 

Header :

- Content-Type: application/json

Body :
| Fields   | Tipe Data | Status   | Description   |
| -------- | --------- | -------- | ------------- |
| name     | String    | required |
| username | String    | required |
| description | String | optional |
| password | String    | required |

<details>
  <summary>Example</summary>

```json
{
    "name" : "",
    "username" : "",
    "description" : "",
    "password" : ""
}
```
</details>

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
| Fields   | Tipe Data | Status   | Description   |
| -------- | --------- | -------- | ------------- |
| username | String    | required |
| password | String    | required |

<details>
  <summary>Example</summary>

```json
{
    "username" : "",
    "password" : ""
}
```
</details>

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
         "token" : "",
         "createdAt" : "date",
         "updatedAt" : "date"
     }
}
```