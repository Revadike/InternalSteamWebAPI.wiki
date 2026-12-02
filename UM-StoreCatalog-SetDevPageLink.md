# POST /um/StoreCatalog/SetDevPageLink/

Calls the `StoreCatalog.SetDevPageLink` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCatalog/SetDevPageLink/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStoreCatalog_SetDevPageLink_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecatalog.proto) protobuf message.
>
> **Message**: `CStoreCatalog_SetDevPageLink_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `link` | object (`CDeveloperPageLink`) | 2 | A `CDeveloperPageLink` object |
> | `remove` | bool | 3 | `TODO` |
> | `update_json_only` | bool | 4 | `TODO` |
> | `skip_clan_permissions` | bool | 5 | `TODO` |
> | `partner_id` | uint32 | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreCatalog_SetDevPageLink_Response`
>
> The `CStoreCatalog_SetDevPageLink_Response` message has no fields.

## Example
`TODO`
