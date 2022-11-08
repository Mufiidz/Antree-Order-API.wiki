Ini adalah antree endpoint untuk AntreeOrder API.

# Table of Content
1. [Add Antree](#post-add-antree)
2. [Detail Antree](#get-detail-antree)
3. [Update Status](#patch-update-status)
4. [About Status Code](#about-status-antree)
5. [Pickup Antree](#patch-pickup-antree)

## `POST` Add Antree

Endpoint : `antree`

Header :

- Content-Type: application/json

Body :
For Antree :

| Fields   | Tipe Data | Status | Description   |
| ------- | --------- | ----------- | -------- |
| merchantId | String | required | -
| userId | String      | required  | -
| totalPrice | int | required | -
| listOrder | List<Order> | required | -

For Order :

| Fields   | Tipe Data | Status | Description   |
| ------- | --------- | ----------- | -------- |
| productId | String | required | -
| note | String      | optional  | -
| quantity | int | required | **default**: 1 <br> **minimum**: 1
| price | int | required | -

<details>
  <summary>Example</summary>
  
  ```json
{
    "merchantId": "",
    "userId": "",
    "totalPrice": 0,
    "listOrder": [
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
    ]
}
```
</details>

Response :

```json
{
    "code" : 0,
    "message" : "Berhasil membuat antrian",
    "data" : {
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
}
```

## `GET` Detail Antree

Endpoint : `antree/detail/{id}`

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required | -

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : {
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
}
```

## `PATCH` Update Status

Endpoint : `antree/{id}` 

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required | -

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| statusId| int    | required  |     -        |

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : {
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
}
```

## About Status Antree

Here it's, the reference regarding the status code.

| Id | Message | Description |
| -- | ------- | ----------- |
| 0  | No Status | -
| 1  | Dalam Antrian | cant verify
| 2  | Dalam Proses | cant verify
| 3  | Siap Diambil | can verify
| 4  | Dialihkan | can verify
| 5  | Selesai | need to verify
| 6  | Dibatalkan | -


## `PATCH` Pickup Antree

Endpoint : `antree/pickup/{id}` 

Header :

- Content-Type: application/json

Path Parameters :
| Path   | Tipe Data | Status | Description   |
| ------ | --------- | ----------- | -------- |
| id | String | required | -

Query Params :

| Query   | Tipe Data |  Status   | Description |
| ------- | --------- | --------- | ----------- |
| isVerify| boolean   | required  | get from scan qrcode & compare it|

Response :

```json
{
    "code" : 0,
    "message" : "Success",
    "data" : {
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
}
```