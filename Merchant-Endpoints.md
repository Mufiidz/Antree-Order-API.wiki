Ini adalah merchant endpoints untuk AntreeOrder API.

# Table of Content
1. [All Merchants](#get-all-merchants)
2. [Merchant Products](#get-merchant-products)
3. [Merchant Status (isOpen)](#patch-merchant-status)
4. [List Antrian Merchant](#get-all-antrian-merchant)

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
      "description": "",
      "isOpen": false
    },
    {
      "id": "",
      "name": "",
      "username": "",
      "description": "",
      "isOpen": false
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
| id      | String    | required  | -           |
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

## `PATCH` Merchant Status

Endpoint : `merchants/detail/{id}` 

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required | -

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| isOpen      | Boolean    | required  | **default**: false |

Response : 

```json
{
  "code" : 0,
  "message" : "Merchant is close",
  "data" : {
    "id": "",
    "name": "",
    "username": "",
    "description":"",
    "isOpen": false,
    "products": [],
    "antrians": [],
    "createdAt": "",
    "updatedAt": "",
  }
}
```

## `GET` All Antrian Merchant

Endpoint : `merchants/antree/{id}` 

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required | -

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| id      | String    | required  | -            |
| statusId | int      | optional  | - |
| date | int | optional | **default**: today |
| month | int | optional | **default**: this month |
| year | int | optional | **default**: this year |
| size    | int       | optional  | **default**: 10<br/>**minimum**: 5  |
| page    | int       | optional  | **default**: 1<br/>**minimum**: 1   |

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : [
      {
        "id": "",
        "merchantId": "",
        "userId": "",
        "totalPrice": 0,
        "remaining":  0,
        "nomor_antri":  0,
        "isVerify": false,
        "status": {
            "id": 0,
            "message": "",
        },
        "orders": [
            {
                "productId": "",
                "note": "",
                "quantity": 0,
                "price": 0
            },
            {
                "productId": "",
                "note": "",
                "quantity": 0,
                "price": 0
            }
        ],
        "createdAt": "",
        "updatedAt": ""
      }
    ]
  }
```