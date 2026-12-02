# GET /um/Player/GetGlobalAchievementPercentages/

Calls the `Player.GetGlobalAchievementPercentages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetGlobalAchievementPercentages/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetGlobalAchievementPercentages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetGlobalAchievementPercentages_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetGlobalAchievementPercentages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `achievements` | array (object (`CPlayer_GetGlobalAchievementPercentages_Response_Achievement`)) | 1 | A list of `CPlayer_GetGlobalAchievementPercentages_Response_Achievement` objects |
> | `groups` | array (object (`CPlayer_GetGlobalAchievementPercentages_Response_Group`)) | 2 | A list of `CPlayer_GetGlobalAchievementPercentages_Response_Group` objects |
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
