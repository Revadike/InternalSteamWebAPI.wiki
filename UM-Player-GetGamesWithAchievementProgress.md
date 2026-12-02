# GET /um/Player/GetGamesWithAchievementProgress/

Calls the `Player.GetGamesWithAchievementProgress` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetGamesWithAchievementProgress/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetGamesWithAchievementProgress_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetGamesWithAchievementProgress_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `skip_unvetted_apps` | bool | 2 | Whether to skip unvetted apps |
> | `language` | string | 3 | The language (e.g. `english`) |
> | `include_groups_without_progress` | bool | 4 | `TODO` |
> | `appids` | array (uint32) | 5 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetGamesWithAchievementProgress_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `groups` | array (object (`CPlayer_GetGamesWithAchievementProgress_Response_GroupProgress`)) | 1 | A list of `CPlayer_GetGamesWithAchievementProgress_Response_GroupProgress` objects |

## Example
`TODO`
