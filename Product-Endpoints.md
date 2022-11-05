Ini adalah product endpoint untuk AntreeOrder API.

# Table of Content
1. [Add Product](#post-add-product)
2. [Detail Product](#get-detail-product)
3. [Update Product](#put-update-product)
4. [Delete Product](#delete-delete-product)

## `POST` Add Product

Endpoint : `products`

Header :

- Content-Type: application/json

Body :
| Fields   | Tipe Data | Status | Description   |
| ------- | --------- | ----------- | -------- |
| merchantId | String | required |
| title | String      | required  |
| category | String | optional | **default**: ""
| quantity | int | optional | **default**: 1 </br> **minimum**: 1
| price | int | optional | **default**: 0 </br> **minimum**: 0

<details>
  <summary>Example</summary>
  
  ```json
{
    "merchantId" : "",
    "title" : "",
    "category" : "",
    "description" : "",
    "quantity" : 1,
    "price" : 0
}
```
</details>

Response :

```json
{
    "code" : 0,
    "message" : "Berhasil menambahkan {title}",
    "data" : {
        "id" : "",
        "merchantId" : "",
        "title" : "",
        "category" : "",
        "description" : "",
        "quantity" : 1,
        "price" : 0,
        "createdAt" : "date",
        "updateAt" : "date"
    }
}
```

## `GET` Detail Product

Endpoint : `products/{id}`

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required |

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : {
        "id" : "",
        "merchantId" : "",
        "title" : "",
        "category" : "",
        "description" : "",
        "quantity" : 1,
        "price" : 0,
        "createdAt" : "date",
        "updateAt" : "date"
    }
}
```

## `PUT` Update Product

Endpoint : `products/{id}`

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required |

Body :
| Fields   | Tipe Data | Status | Description   |
| ------- | --------- | ----------- | -------- |
| merchantId | String | required |
| title | String      | required  |
| category | String | optional | **default**: ""
| quantity | int | optional | **default**: 1 </br> **minimum**: 1
| price | int | optional | **default**: 0 </br> **minimum**: 0

<details>
  <summary>Example</summary>
  
  ```json
{
    "merchantId" : "",
    "title" : "",
    "category" : "",
    "description" : "",
    "quantity" : 1,
    "price" : 0
}
```
</details>

Response :

```json
{
    "code" : 0,
    "message" : "Berhasil memperbarui {id}",
    "data" : {
        "id" : "",
        "merchantId" : "",
        "title" : "",
        "category" : "",
        "description" : "",
        "quantity" : 1,
        "price" : 0,
        "createdAt" : "date",
        "updateAt" : "date"
    }
}
```

## `DELETE` Delete Product

Endpoint : `products/{id}`

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required |

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : "Berhasil menghapus {id}"
}
```