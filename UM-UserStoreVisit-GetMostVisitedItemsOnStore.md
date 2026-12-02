# GET /um/UserStoreVisit/GetMostVisitedItemsOnStore/

Calls the `UserStoreVisit.GetMostVisitedItemsOnStore` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserStoreVisit/GetMostVisitedItemsOnStore/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CUserStoreVisit_GetMostVisitedItemsOnStore_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_userstorevisit.proto) protobuf message |
>
> **Message**: `CUserStoreVisit_GetMostVisitedItemsOnStore_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 2 | The data to include in the response |
> | `count` | uint32 | 3 | The number of items |

## Response
> ### 200 OK
>
> **Message**: `CUserStoreVisit_GetMostVisitedItemsOnStore_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `item_ids` | array (object (`StoreItemID`)) | 1 | A list of `StoreItemID` objects |
> | `items` | array (object (`StoreItem`)) | 2 | A list of `StoreItem` objects |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/UserStoreVisit/GetMostVisitedItemsOnStore/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "item_ids": [
        {
            "appid": 730
        },
        {
            "packageid": 54029
        },
        {
            "appid": 2139460
        },
        "..."
    ]
}
```
