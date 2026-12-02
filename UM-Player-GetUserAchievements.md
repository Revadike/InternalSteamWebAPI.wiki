# GET /um/Player/GetUserAchievements/

Calls the `Player.GetUserAchievements` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetUserAchievements/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetUserAchievements_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetUserAchievements_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetUserAchievements_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `achievements` | array (object (`CPlayer_GetUserAchievements_Response_Achievement`)) | 1 | A list of `CPlayer_GetUserAchievements_Response_Achievement` objects |
> | `schema_version` | int32 | 2 | `TODO` |
> | `schema_hash` | uint32 | 3 | `TODO` |
> | `groups` | array (object (`CPlayer_GetUserAchievements_Response_Group`)) | 4 | A list of `CPlayer_GetUserAchievements_Response_Group` objects |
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
