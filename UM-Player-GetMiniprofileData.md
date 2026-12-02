# GET /um/Player/GetMiniprofileData/

Calls the `Player.GetMiniprofileData` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetMiniprofileData/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetMiniprofileData_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetMiniprofileData_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `language` | string | 3 | The language (e.g. `english`) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetMiniprofileData_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `level` | uint32 | 1 | `TODO` |
> | `persona_name` | string | 2 | `TODO` |
> | `avatar_hash` | string | 3 | `TODO` |
> | `nickname` | string | 4 | `TODO` |
> | `favorite_badge` | object (`CPlayer_GetMiniprofileData_Response_FavoriteBadge`) | 5 | A `CPlayer_GetMiniprofileData_Response_FavoriteBadge` object |
> | `playtime` | object (`CPlayer_GetMiniprofileData_Response_Playtime`) | 6 | A `CPlayer_GetMiniprofileData_Response_Playtime` object |
> | `in_game` | object (`CPlayer_GetMiniprofileData_Response_InGame`) | 7 | A `CPlayer_GetMiniprofileData_Response_InGame` object |
> | `mini_profile_background` | object (`ProfileItem`) | 8 | A `ProfileItem` object |
> | `avatar_frame` | object (`ProfileItem`) | 9 | A `ProfileItem` object |
> | `animated_avatar` | object (`ProfileItem`) | 10 | A `ProfileItem` object |
> | `golden_profile_appid` | uint32 | 11 | `TODO` |

## Example
`TODO`
