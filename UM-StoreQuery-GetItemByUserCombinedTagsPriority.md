# GET /um/StoreQuery/GetItemByUserCombinedTagsPriority/

Calls the `StoreQuery.GetItemByUserCombinedTagsPriority` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/GetItemByUserCombinedTagsPriority/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_GetItemByUserCombinedTagsPriority_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_GetItemByUserCombinedTagsPriority_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sort` | int32 | 1 | An enum value |
> | `max_items` | uint32 | 2 | `TODO` |
> | `randomize` | bool | 3 | `TODO` |
> | `include_packages` | bool | 4 | `TODO` |
> | `include_bundles` | bool | 5 | `TODO` |
> | `filters` | object (`CStorePageFilter`) | 6 | The filters |
> | `context` | object (`StoreBrowseContext`) | 7 | The store context |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreQuery_GetItemByUserCombinedTagsPriority_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `tagid` | array (uint32) | 1 | `TODO` |
> | `store_item_ids` | array (object (`StoreItemID`)) | 2 | A list of `StoreItemID` objects |
> | `tag_name` | array (string) | 3 | `TODO` |

## Example
`TODO`
