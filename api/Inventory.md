# Inventory API Endpoints

#### Contents

- [List inventory items](#list-inventory-items)
- [Get an item from inventory by ID](#get-an-item-from-inventory-by-id)
- [Create a new inventory item](#create-a-new-inventory-item)
- [Update an inventory item](#update-an-inventory-item)
- [Delete an inventory item](#delete-an-inventory-item)
- [Get interested buyers](#get-interested-buyers)
- [Add an interested buyer](#add-an-interested-buyer)
- [Delete an interested buyer](#delete-an-interested-buyer)

## List inventory items

### GET `/api/inventory`

###### Example request

```
GET /api/inventory
```

###### Example response body

```jsonc
[
  {
    "id": "antique_bed",
    "category": "Bed",
    "color": "Brown",
    "sellPrice": 7000,
    "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueBedW_Remake_0_0",
    "name": "antique bed",
    "interestedBuyers": [
      "d4357bcf-dedf-453f-adb1-e6f6d0cdd041"
      "28c566ef-9b04-4dd7-99c3-a1e6e69aed64",
      "f9109f6d-f263-4630-b5c5-57615b91ee00",
    ],
    "createdAt": "2023-04-20T20:09:23.155Z",
    "updatedAt": "2023-04-20T20:09:23.155Z"
  },
  {
    "id": "antique_chair",
    "category": "Chair",
    "color": "Brown",
    "sellPrice": 2500,
    "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
    "name": "antique chair",
    "interestedBuyers": [
      "78268dcc-4256-4a91-ae89-82ef83ee6ec3"
    ],
    "createdAt": "2023-04-20T20:09:23.155Z",
    "updatedAt": "2023-04-20T20:09:23.155Z"
  },
  // ...
]
```

### Parameters for "List inventory items"

### HTTP response status codes for "List inventory items"

| Status code | Description |
| --- | --- |
| `200` | OK |

## Get an item from inventory by ID

### GET `/api/inventory/{id}`

###### Example request

```
GET /api/inventory/antique_chair
```

###### Example response body

```jsonc
{
  "id": "antique_chair",
  "category": "Chair",
  "color": "Brown",
  "sellPrice": 2500,
  "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
  "name": "antique chair",
  "interestedBuyers": [
    "78268dcc-4256-4a91-ae89-82ef83ee6ec3"
  ],
  "createdAt": "2023-04-20T20:09:23.155Z",
  "updatedAt": "2023-04-20T20:09:23.155Z"
}
```

### Parameters for "Get an item from inventory by ID"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the inventory item. |

### HTTP response status codes for "Get an item from inventory by ID"

| Status code | Description |
| --- | --- |
| `200` | OK |
| `404` | Resource not found |

## Create a new inventory item

### POST `/api/inventory/`

###### Example request

```
POST /api/inventory/
```

###### Example request body

```jsonc
{
  "id": "happychair",
  "category": "Chair",
  "name": "happy chair"
}
```

###### Example response body

```jsonc
{
  "id": "happychair",
  "category": "Chair",
  "color": null,
  "sellPrice": null,
  "imageUri": null,
  "name": "happy chair",
  "interestedBuyers": [],
  "createdAt": "2023-04-21T20:09:23.155Z",
  "updatedAt": "2023-04-21T20:09:23.155Z"
}
```

### Parameters for "Create a new inventory item"

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |
| ***name*** | `string` | The name of the item. |
| ***category*** | `string` or `null` | The item's category. |
| ***color*** | `string` or `null` | The item's color. |
| ***sellPrice*** | `number` or `null` | The sell price of the item. |
| ***imageUri*** | `string` or `null` | The URI to an image of the item. |


### HTTP response status codes for "Create a new inventory item"

| Status code | Description |
| --- | --- |
| `201` | OK |
| `422` | Missing required fields |
| `409` | Resource already exists |

## Update an inventory item

### PATCH `/api/inventory/{id}`

###### Example request

```
PATCH /api/inventory/antique_chair
```

###### Example request body

```jsonc
{
  "sellPrice": 5000
}
```

###### Example response body

```jsonc
{
  "id": "antique_chair",
  "category": "Chair",
  "color": "Brown",
  "sellPrice": 5000,
  "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
  "name": "antique chair",
  "interestedBuyers": [
    "78268dcc-4256-4a91-ae89-82ef83ee6ec3"
  ],
  "createdAt": "2023-04-20T20:09:23.155Z",
  "updatedAt": "2023-04-21T20:09:23.155Z"
}
```

### Parameters for "Update an inventory item"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***name*** | `string` or `null` | The name of the item. |
| ***category*** | `string` or `null` | The item's category. |
| ***color*** | `string` or `null` | The item's color. |
| ***sellPrice*** | `number` or `null` | The sell price of the item. |
| ***imageUri*** | `string` or `null` | The URI to an image of the item. |

### HTTP response status codes for "Update an inventory item"

| Status code | Description |
| --- | --- |
| `200` | OK |
| `404` | Resource not found |

## Delete an inventory item

### DELETE `/api/inventory/{id}`

###### Example request

```
DELETE /api/inventory/antique_chair
```

###### Example response body

No response body.

### Parameters for "Delete an inventory item"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |

### HTTP response status codes for "Delete an inventory item"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resource not found |

## Get interested buyers

### GET `/api/inventory/{id}/buyers`

###### Example request

```
GET /api/inventory/antique_chair/buyers
```

###### Example response body

```jsonc
[
  {
    "id": "4e6c5d1f-a58a-4bcc-b0b1-bb9eb0993c84",
    "name": "Andrzej Sibiya",
    "email": "hiroshi_fernandez@ig.biz",
    "createdAt": "2023-04-20T22:33:27.428Z",
    "updatedAt": "2023-04-20T22:33:27.428Z"
  },
  {
    "id": "1281eaaf-8368-45f4-bdff-167d5835a3af",
    "name": "Jin Magnússon",
    "email": "hiroshi+ortiz245@telenet.org",
    "createdAt": "2023-04-20T22:33:27.428Z",
    "updatedAt": "2023-04-20T22:33:27.428Z"
  },
  {
    "id": "7052c936-8a44-4dd3-9dcb-6d1b54f2acaf",
    "name": "Gary Łuczak",
    "email": "ryanendo@outlook.net",
    "createdAt": "2023-04-20T22:33:27.428Z",
    "updatedAt": "2023-04-20T22:33:27.428Z"
  }
]
```

### Parameters for "Get interested buyers"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |

### HTTP response status codes for "Get interested buyers"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resource not found |

## Add an interested buyer

### POST `/api/inventory/{id}/buyers`

###### Example request

```
POST /api/inventory/antique_chair/buyers
```

###### Example request body

```jsonc
{
  "buyerId": "ad505157-3af6-47db-a46e-b5799733eb75"
}
```

###### Example response body

```jsonc
{
  "id": "antique_chair",
  "category": "Chair",
  "color": "Brown",
  "sellPrice": 5000,
  "imageUri": "https://acnhapi.com/v1/images/furniture/FtrAntiqueChairS_Remake_0_0",
  "name": "antique chair",
  "interestedBuyers": [
    "4e6c5d1f-a58a-4bcc-b0b1-bb9eb0993c84",
    "1281eaaf-8368-45f4-bdff-167d5835a3af",
    "7052c936-8a44-4dd3-9dcb-6d1b54f2acaf",
    "ad505157-3af6-47db-a46e-b5799733eb75"
  ],
  "createdAt": "2023-04-20T20:09:23.155Z",
  "updatedAt": "2023-04-21T20:09:23.155Z"
}
```

### Parameters for "Add an interested buyer"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***buyerId*** | `string` | The unique identifier of the buyer. |

### HTTP response status codes for "Add an interested buyer"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resources not found |
| `409` | Interested buyer already exists |

## Delete an interested buyer

### DELETE `/api/inventory/{id}/buyers`

###### Example request

```
DELETE /api/inventory/antique_chair/buyers
```

###### Example request body

```jsonc
{
  "buyerId": "ad505157-3af6-47db-a46e-b5799733eb75"
}
```

###### Example response body

No response body.

### Parameters for "Delete an interested buyer"

###### Path parameters

| Name | Type | Description |
| --- | --- | --- |
| ***id*** | `string` | The unique identifier of the item. |

###### Body parameters

| Name | Type | Description |
| --- | --- | --- |
| ***buyerId*** | `string` | The unique identifier of the buyer. |

### HTTP response status codes for "Delete an interested buyer"

| Status code | Description |
| --- | --- |
| `204` | OK |
| `404` | Resources not found |
| `422` | Missing required fields |
| `304` | No modifications were made (likely because `buyerId` was not in the interested buyers array) |