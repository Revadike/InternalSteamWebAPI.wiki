# POST /um/Player/RecordDisconnectedPlaytime/

Calls the `Player.RecordDisconnectedPlaytime` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/RecordDisconnectedPlaytime/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_RecordDisconnectedPlaytime_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_RecordDisconnectedPlaytime_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `play_sessions` | array (object (`CPlayer_RecordDisconnectedPlaytime_Request_PlayHistory`)) | 3 | A list of `CPlayer_RecordDisconnectedPlaytime_Request_PlayHistory` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_RecordDisconnectedPlaytime_Response`
>
> The `CPlayer_RecordDisconnectedPlaytime_Response` message has no fields.

## Example
`TODO`
