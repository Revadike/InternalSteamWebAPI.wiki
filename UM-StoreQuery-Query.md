# GET /um/StoreQuery/Query/

Calls the `StoreQuery.Query` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/Query/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_Query_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_Query_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `query_name` | string | 1 | `TODO` |
> | `query` | object (`CStoreQueryParams`) | 2 | A `CStoreQueryParams` object |
> | `context` | object (`StoreBrowseContext`) | 3 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 4 | The data to include in the response |
> | `override_country_code` | string | 5 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreQuery_Query_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `metadata` | object (`CStoreQueryResultMetadata`) | 1 | A `CStoreQueryResultMetadata` object |
> | `ids` | array (object (`StoreItemID`)) | 2 | A list of store item IDs (`appid`, `packageid` or `bundleid`) |
> | `store_items` | array (object (`StoreItem`)) | 3 | The store items |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
