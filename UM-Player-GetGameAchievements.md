# GET /um/Player/GetGameAchievements/

Calls the `Player.GetGameAchievements` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetGameAchievements/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetGameAchievements_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetGameAchievements_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `language` | string | 2 | The language (e.g. `english`) |
> | `hash_only` | bool | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetGameAchievements_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `achievements` | array (object (`CPlayer_GetGameAchievements_Response_Achievement`)) | 1 | A list of `CPlayer_GetGameAchievements_Response_Achievement` objects |
> | `schema_version` | int32 | 2 | `TODO` |
> | `groups` | array (object (`CPlayer_GetGameAchievements_Response_Group`)) | 3 | A list of `CPlayer_GetGameAchievements_Response_Group` objects |
> | `schema_hash` | uint32 | 4 | `TODO` |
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
