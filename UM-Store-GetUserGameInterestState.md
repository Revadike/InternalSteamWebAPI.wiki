# POST /um/Store/GetUserGameInterestState/

Calls the `Store.GetUserGameInterestState` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetUserGameInterestState/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_GetUserGameInterestState_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_GetUserGameInterestState_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `store_appid` | uint32 | 2 | `TODO` |
> | `beta_appid` | uint32 | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_GetUserGameInterestState_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `owned` | bool | 1 | `TODO` |
> | `wishlist` | bool | 2 | `TODO` |
> | `ignored` | bool | 3 | `TODO` |
> | `following` | bool | 4 | `TODO` |
> | `in_queues` | array (int32) | 5 | An enum value |
> | `queues_with_skip` | array (int32) | 6 | An enum value |
> | `queue_items_remaining` | array (int32) | 7 | `TODO` |
> | `queue_items_next_appid` | array (uint32) | 8 | `TODO` |
> | `temporarily_owned` | bool | 9 | `TODO` |
> | `queues` | array (object (`CStore_GetUserGameInterestState_Response_InQueue`)) | 10 | A list of `CStore_GetUserGameInterestState_Response_InQueue` objects |
> | `ignored_reason` | int32 | 11 | `TODO` |
> | `beta_status` | int32 | 12 | An enum value |

## Example
`TODO`
