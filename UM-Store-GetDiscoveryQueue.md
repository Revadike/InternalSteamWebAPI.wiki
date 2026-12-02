# GET /um/Store/GetDiscoveryQueue/

Calls the `Store.GetDiscoveryQueue` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetDiscoveryQueue/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetDiscoveryQueue_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetDiscoveryQueue_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `queue_type` | int32 | 1 | The discovery queue type |
> | `country_code` | string | 2 | The country code of the region (e.g. `US`) |
> | `rebuild_queue` | bool | 3 | Whether to rebuild the queue |
> | `settings_changed` | bool | 4 | `TODO` |
> | `settings` | object (`CStoreDiscoveryQueueSettings`) | 5 | A `CStoreDiscoveryQueueSettings` object |
> | `rebuild_queue_if_stale` | bool | 6 | Whether to rebuild the queue when it is stale |
> | `ignore_user_preferences` | bool | 8 | `TODO` |
> | `no_experimental_results` | bool | 9 | `TODO` |
> | `experimental_cohort` | uint32 | 10 | `TODO` |
> | `debug_get_solr_query` | bool | 11 | `TODO` |
> | `store_page_filter` | object (`CStorePageFilter`) | 12 | A `CStorePageFilter` object |
> | `context` | object (`StoreBrowseContext`) | 13 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 14 | The data to include in the response |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetDiscoveryQueue_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | array (uint32) | 1 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `country_code` | string | 2 | The country code of the region (e.g. `US`) |
> | `settings` | object (`CStoreDiscoveryQueueSettings`) | 3 | A `CStoreDiscoveryQueueSettings` object |
> | `skipped` | int32 | 4 | `TODO` |
> | `exhausted` | bool | 5 | `TODO` |
> | `experimental_cohort` | uint32 | 6 | `TODO` |
> | `debug_solr_query` | string | 7 | `TODO` |
> | `store_items` | array (object (`StoreItem`)) | 8 | The store items |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
GET https://store.steampowered.com/um/Store/GetDiscoveryQueue/?input_protobuf_encoded=CAASAk5MGAAwAQ%3D%3D
```
```json
{
    "queue_type": 0,
    "country_code": "NL",
    "rebuild_queue": false,
    "rebuild_queue_if_stale": true
}
```
`X-eresult: 1`
```json
{
    "appids": [
        3224600,
        5335510,
        5527800,
        "..."
    ],
    "country_code": "NL",
    "settings": {
        "include_coming_soon": true
    },
    "skipped": 12029,
    "exhausted": false,
    "experimental_cohort": 0
}
```
