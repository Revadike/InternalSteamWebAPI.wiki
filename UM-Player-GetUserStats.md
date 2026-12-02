# GET /um/Player/GetUserStats/

Calls the `Player.GetUserStats` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetUserStats/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetUserStats_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetUserStats_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `sha_schema` | bytes | 3 | `TODO` |
> | `crc_stats` | uint32 | 4 | `TODO` |
> | `crc_schema` | uint32 | 5 | `TODO` |
> | `app_running` | bool | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetUserStats_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sha_schema` | bytes | 1 | `TODO` |
> | `crc_stats` | uint32 | 2 | `TODO` |
> | `schema` | bytes | 3 | `TODO` |
> | `stats` | array (object (`CPlayer_GetUserStats_Response_Stats`)) | 4 | A list of `CPlayer_GetUserStats_Response_Stats` objects |
> | `crc_schema` | uint32 | 5 | `TODO` |

## Example
`TODO`
