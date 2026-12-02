# GET /um/Player/GetNewSteamAnnouncementState/

Calls the `Player.GetNewSteamAnnouncementState` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetNewSteamAnnouncementState/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetNewSteamAnnouncementState_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetNewSteamAnnouncementState_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | int32 | 1 | The language (e.g. `english`) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetNewSteamAnnouncementState_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `state` | int32 | 1 | An enum value |
> | `announcement_headline` | string | 2 | `TODO` |
> | `announcement_url` | string | 3 | `TODO` |
> | `time_posted` | uint32 | 4 | `TODO` |
> | `announcement_gid` | uint64 | 5 | `TODO` |

## Example
`TODO`
