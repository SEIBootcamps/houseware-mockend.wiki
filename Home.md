# REST API Documentation

#### Contents

- [List housewares](#list-housewares)
- [Get a houseware by ID](#get-a-houseware-by-id)
- [Create a new houseware](#create-a-new-houseware)
- [Update a houseware](#update-a-houseware)
- [Delete a houseware](#delete-a-houseware)
- [List inventory records](#list-inventory-records)
- [Get inventory record by houseware ID](#get-inventory-record-by-houseware-id)
- [Create a new inventory record](#create-a-new-inventory-record)
- [Update an inventory record](#update-an-inventory-record)

## List housewares

### GET `/api/housewares`

###### Example request

```
GET /api/housewares
```

###### Example response

```jsonc
[
  {
    "id": "antique_bed",
    "category": "Bed",
    "color": "Brown",
    "buyPrice": 28000,
    "sellPrice": 7000,
    "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueBedW_Remake_0_0",
    "name": "antique bed",
    "createdAt": "2023-04-19T20:31:01.799Z",
    "updatedAt": "2023-04-19T20:31:01.799Z"
  },
  {
    "id": "antique_chair",
    "category": "Chair",
    "color": "Brown",
    "buyPrice": 10000,
    "sellPrice": 2500,
    "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
    "name": "antique chair",
    "createdAt": "2023-04-19T20:31:01.799Z",
    "updatedAt": "2023-04-19T20:31:01.799Z"
  },
  // ...
]
```


### Parameters for "List housewares"

###### Query parameters

| Name | Type | Description |
| --- | --- | --- |
| ***since*** | `string` | Only show items updated after the given time. This is a timestamp in ISO 8601 format: `YYY-MM-DDTHH:MM:SSZ` |

### HTTP response status codes for "List housewares"

| Status code | Description |
| --- | --- |
| `200` | OK |

## Get a houseware by ID

### GET `/api/housewares/{id}`

###### Example request

```
GET /api/housewares/antique_chair
```

###### Example response

```jsonc
{
  "id": "antique_chair",
  "category": "Chair",
  "color": "Brown",
  "buyPrice": 10000,
  "sellPrice": 2500,
  "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
  "name": "antique chair",
  "createdAt": "2023-04-19T20:31:01.799Z",
  "updatedAt": "2023-04-19T20:31:01.799Z"
}
```

### Parameters for "Get houseware by ID"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the houseware. |

### HTTP response status codes for "Get houseware by ID"

| Status code | Description |
| --- | --- |
| `200` | OK |
| `404` | Resource not found |

## Create a new houseware

### POST `/api/housewares/`

###### Example request

```
POST /api/housewares/
```

###### Example request body

```jsonc
{
  "id": "happychair",
  "category": "Chair",
  "name": "happy chair"
}
```

###### Example response

```jsonc
{
  "id": "happychair",
  "category": "Chair",
  "color": null,
  "buyPrice": null,
  "sellPrice": null,
  "imageUri": null,
  "name": "happy chair",
  "createdAt": "2023-04-19T20:32:50.665Z",
  "updatedAt": "2023-04-19T20:45:39.245Z"
}
```

### Parameters for "Create a new houseware"

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the houseware. |
| ***name*** | `string` | The name of the houseware. |
| ***category*** | `string` or `null` | The houseware's category. |
| ***color*** | `string` or `null` | The houseware's color. |
| ***buyPrice*** | `number` or `null` | The buy price of the houseware. |
| ***sellPrice*** | `number` or `null` | The sell price of the houseware. |
| ***imageUri*** | `string` or `null` | The URI to an image of the houseware. |


### HTTP response status codes for "Create a new houseware"

| Status code | Description |
| --- | --- |
| `201` | OK |
| `422` | Missing required fields |
| `409` | Resource already exists |

## Update a houseware

### PATCH `/api/housewares/{id}`

###### Example request

```
PATCH /api/housewares/antique_chair
```

###### Example request body

```jsonc
{
  "sellPrice": 5000
}
```

###### Example response

```jsonc
{
  "id": "antique_chair",
  "category": "Chair",
  "color": "Brown",
  "buyPrice": 10000,
  "sellPrice": 5000,
  "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
  "name": "antique chair",
  "createdAt": "2023-04-19T20:31:01.799Z",
  "updatedAt": "2023-04-19T20:50:01.799Z"
}
```

### Parameters for "Update a houseware"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the houseware. |

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***name*** | `string` or `null` | The name of the houseware. |
| ***category*** | `string` or `null` | The houseware's category. |
| ***color*** | `string` or `null` | The houseware's color. |
| ***buyPrice*** | `number` or `null` | The buy price of the houseware. |
| ***sellPrice*** | `number` or `null` | The sell price of the houseware. |
| ***imageUri*** | `string` or `null` | The URI to an image of the houseware. |

### HTTP response status codes for "Update a houseware"

| Status code | Description |
| --- | --- |
| `200` | OK |
| `404` | Resource not found |

## Delete a houseware

### DELETE `/api/housewares/{id}`

###### Example request

```
DELETE /api/housewares/antique_chair
```

###### Example response

Response will be empty.

### Parameters for "Delete a houseware"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the houseware. |

### HTTP response status codes for "Delete a houseware"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resource not found |

## List inventory records

### GET `/api/inventory`

###### Example request

```
GET /api/inventory
```

###### Example response

```jsonc
[
  {
    "itemId": "antique_bed",
    "quantity": 5,
    "createdAt": "2023-04-19T20:31:01.799Z",
    "updatedAt": "2023-04-19T20:31:01.799Z"
  },
  {
    "itemId": "antique_chair",
    "quantity": 1,
    "createdAt": "2023-04-19T20:31:01.799Z",
    "updatedAt": "2023-04-19T20:31:01.799Z"
  },
  // ...
]
```

### Parameters for "List inventory records"

###### Query parameters

| Name | Type | Description |
| --- | --- | --- |
| ***since*** | `string` | Only show items updated after the given time. This is a timestamp in ISO 8601 format: `YYY-MM-DDTHH:MM:SSZ` |

### HTTP response status codes for "List inventory records"

| Status code | Description |
| --- | --- |
| `200` | OK |

## Get inventory record by houseware ID

### GET `/api/inventory/{itemId}`

###### Example request

```
GET /api/inventory/antique_chair
```

###### Example response

```jsonc
{
  "itemId": "antique_chair",
  "quantity": 1,
  "createdAt": "2023-04-19T20:31:01.799Z",
  "updatedAt": "2023-04-19T20:31:01.799Z"
}
```

### Parameters for "Get inventory record by houseware ID"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***itemId*** | `string` | The unique identifier of the houseware. |

### HTTP response status codes for "Get inventory record by houseware ID"

| Status code | Description |
| --- | --- |
| `200` | OK |
| `404` | Resource not found |

## Create a new inventory record

### POST `/api/inventory/`

###### Example request

```
POST /api/inventory/
```

###### Example request body

```jsonc
{
  "itemId": "happychair",
  "quantity": 10
}
```

###### Example response

```jsonc
{
  "itemId": "happychair",
  "quantity": 10,
  "createdAt": "2023-04-19T20:31:01.799Z",
  "updatedAt": "2023-04-19T20:31:01.799Z"
}
```

### Parameters for "Create a new inventory record"

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***itemId*** | `string` | The unique identifier of the houseware. |
| ***quantity*** | `string` or `null` | The number of items in stock. Defaults to `0` if this is `null`. |


### HTTP response status codes for "Create a new inventory record"

| Status code | Description |
| --- | --- |
| `201` | OK |
| `422` | Missing required fields |
| `409` | Resource already exists |

## Update an inventory record

### PATCH `/api/inventory/{itemId}`

###### Example request

```
PATCH /api/inventory/antique_chair
```

###### Example request body

```jsonc
{
  "quantity": 9,
}
```

###### Example response

```jsonc
{
  "id": "antique_chair",
  "quantity": 9,
  "createdAt": "2023-04-19T20:31:01.799Z",
  "updatedAt": "2023-04-19T20:50:01.799Z"
}
```

### Parameters for "Update an inventory record"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***itemId*** | `string` | The unique identifier of the houseware associated with the inventory record. |

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***quantity*** | `number` | The number of items in stock. |

###### Example request

```
DELETE /api/inventory/antique_chair
```

###### Example response

Response will be empty.

### Parameters for "Delete an inventory record"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***itemId*** | `string` | The unique identifier of the houseware associated with the inventory record. |

### HTTP response status codes for "Delete an inventory record"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resource not found |
