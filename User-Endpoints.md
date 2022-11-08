Ini adalah user endpoint untuk AntreeOrder API.

# Table of Content
1. [List Antrian User](#get-all-antrian-user)

## `GET` All Antrian User

Endpoint : `user/antree/{id}` 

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