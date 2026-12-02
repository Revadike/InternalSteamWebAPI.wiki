# POST /um/Player/GetAchievementsProgress/

Calls the `Player.GetAchievementsProgress` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetAchievementsProgress/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_GetAchievementsProgress_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_GetAchievementsProgress_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `language` | string | 2 | The language (e.g. `english`) |
> | `appids` | array (uint32) | 3 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `include_unvetted_apps` | bool | 4 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetAchievementsProgress_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `achievement_progress` | array (object (`CPlayer_GetAchievementsProgress_Response_AchievementProgress`)) | 1 | A list of `CPlayer_GetAchievementsProgress_Response_AchievementProgress` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
