# GET /um/Player/GetTopAchievementsForGames/

Calls the `Player.GetTopAchievementsForGames` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetTopAchievementsForGames/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetTopAchievementsForGames_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetTopAchievementsForGames_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `language` | string | 2 | The language (e.g. `english`) |
> | `max_achievements` | uint32 | 3 | `TODO` |
> | `appids` | array (uint32) | 4 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetTopAchievementsForGames_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `games` | array (object (`CPlayer_GetTopAchievementsForGames_Response_Game`)) | 1 | A list of `CPlayer_GetTopAchievementsForGames_Response_Game` objects |

## Example
`TODO`
