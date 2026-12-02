# POST /um/Store/GetWishlistDemoEmailStatus/

Calls the `Store.GetWishlistDemoEmailStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetWishlistDemoEmailStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_GetWishlistDemoEmailStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_GetWishlistDemoEmailStatus_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `demo_appid` | uint32 | 2 | `TODO` |
> | `allow_late_firing` | bool | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_GetWishlistDemoEmailStatus_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `can_fire` | bool | 1 | `TODO` |
> | `time_staged` | uint32 | 2 | `TODO` |
> | `demo_release_date` | uint32 | 3 | `TODO` |

## Example
`TODO`
