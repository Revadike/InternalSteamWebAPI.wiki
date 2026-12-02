# GET /um/StoreQuery/SearchSuggestions/

Calls the `StoreQuery.SearchSuggestions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/SearchSuggestions/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_SearchSuggestions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_SearchSuggestions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `query_name` | string | 1 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `search_term` | string | 3 | `TODO` |
> | `max_results` | uint32 | 4 | `TODO` |
> | `filters` | object (`CStoreQueryFilters`) | 5 | The filters |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 6 | The data to include in the response |
> | `use_spellcheck` | bool | 7 | `TODO` |
> | `search_tags` | bool | 8 | `TODO` |
> | `search_creators` | bool | 9 | `TODO` |
> | `use_name_match_scoring` | bool | 11 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreQuery_SearchSuggestions_Response`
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
