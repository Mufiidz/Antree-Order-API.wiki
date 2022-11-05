Ini adalah merchant endpoints untuk AntreeOrder API.

# Table of Content
1. [All Merchants](#get-all-merchants)
2. [Merchant Products](#get-merchant-products)

## `GET` All Merchants

Endpoint : `merchants` 

Header :

- Content-Type: application/json

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| size    | int       | optional  | **default**: 10<br/>**minimum**: 5  |
| page    | int       | optional  | **default**: 1<br/>**minimum**: 1   |

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data": [
    {
      "id": "",
      "name": "",
      "username": "",
      "description": ""
    },
    {
      "id": "",
      "name": "",
      "username": "",
      "description": ""
    },
  ],
  "page": {
    "size": 10,
    "total": 2,
    "current_page": 1,
    "total_page": 1
  }
}
```

## `GET` Merchant Products

Endpoint : `merchants/products` 

Header :

- Content-Type: application/json

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| id      | String    | required  |             |
| size    | int       | optional  | **default**: 10<br/>**minimum**: 5  |
| page    | int       | optional  | **default**: 1<br/>**minimum**: 1   |

Response :

```json
{
    "code" : 0,
    "status" : "",
    "data": [
    {
      "id" : "",
      "merchantId" : "",
      "title" : "",
      "category" : "",
      "description" : "",
      "quantity" : 1,
      "price" : 0
    },
    {
      "id" : "",
      "merchantId" : "",
      "title" : "",
      "category" : "",
      "description" : "",
      "quantity" : 1,
      "price" : 0
    },
  ],
  "page": {
    "size": 10,
    "total": 2,
    "current_page": 1,
    "total_page": 1
  }
}
```