# GET /um/StoreQuery/GetSaleBrowserItems/

Calls the `StoreQuery.GetSaleBrowserItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/GetSaleBrowserItems/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_GetSaleBrowserItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_GetSaleBrowserItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `flavor` | int32 | 2 | An enum value |
> | `store_page_filter` | object (`CStorePageFilter`) | 3 | A `CStorePageFilter` object |
> | `excluded_content_descriptors` | array (int32) | 4 | An enum value |
> | `start` | int32 | 5 | The starting offset |
> | `count` | int32 | 6 | The number of items |
> | `prioritize_discounts` | bool | 7 | `TODO` |
> | `allow_demos` | bool | 8 | `TODO` |
> | `request_facet_counts` | bool | 9 | `TODO` |
> | `search_term` | string | 10 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreQuery_GetSaleBrowserItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ids` | array (object (`StoreItemID`)) | 1 | A list of store item IDs (`appid`, `packageid` or `bundleid`) |
> | `total_matching` | int32 | 2 | `TODO` |
> | `more_results_remaining` | bool | 3 | `TODO` |
> | `facet_fields` | array (object (`CStoreQuery_GetSaleBrowserItems_Response_FacetField`)) | 4 | A list of `CStoreQuery_GetSaleBrowserItems_Response_FacetField` objects |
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
