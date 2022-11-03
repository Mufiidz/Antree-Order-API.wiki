Ini adalah merchant endpoints untuk AntreeOrder API.

# Table of Content
1. [All Merchants](#get-all-merchants)

## `GET` All Merchants

Endpoint : `merchants` 

Header :

- Content-Type: application/json

Query Params :

| Query   | Tipe Data | description | fields   |
| ------- | --------- | ----------- | -------- |
| size    | int       | **default**: 10<br/>**minimum**: 5  | optional |
| page    | int       | **default**: 1<br/>**minimum**: 1   | optional |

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
