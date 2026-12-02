# POST /um/Player/GetDurationControl/

Calls the `Player.GetDurationControl` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetDurationControl/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_GetDurationControl_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_GetDurationControl_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetDurationControl_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `is_enabled` | bool | 1 | `TODO` |
> | `seconds` | int32 | 2 | `TODO` |
> | `seconds_today` | int32 | 3 | `TODO` |
> | `is_steamchina_account` | bool | 4 | `TODO` |
> | `is_age_verified` | bool | 5 | `TODO` |
> | `seconds_allowed_today` | uint32 | 6 | `TODO` |
> | `age_verification_pending` | bool | 7 | `TODO` |
> | `block_minors` | bool | 8 | `TODO` |

## Example
`TODO`
