# GET /um/StoreQuery/MoreLikeThis/

Calls the `StoreQuery.MoreLikeThis` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/MoreLikeThis/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_MoreLikeThis_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_MoreLikeThis_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `query_name` | string | 1 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |
> | `item_id` | object (`StoreItemID`) | 4 | A `StoreItemID` object |
> | `count` | int32 | 5 | The number of items |
> | `filters` | object (`CStoreQueryFilters`) | 6 | The filters |
> | `options` | object (`CStoreQuery_MoreLikeThis_Request_MoreLikeThisOptions`) | 7 | A `CStoreQuery_MoreLikeThis_Request_MoreLikeThisOptions` object |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreQuery_MoreLikeThis_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `metadata` | object (`CStoreQueryResultMetadata`) | 1 | A `CStoreQueryResultMetadata` object |
> | `ids` | array (object (`StoreItemID`)) | 2 | A list of store item IDs (`appid`, `packageid` or `bundleid`) |
> | `store_items` | array (object (`StoreItem`)) | 3 | The store items |

## Example
`TODO`
