# POST /um/Player/UpdateSteamAnnouncementLastRead/

Calls the `Player.UpdateSteamAnnouncementLastRead` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/UpdateSteamAnnouncementLastRead/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_UpdateSteamAnnouncementLastRead_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_UpdateSteamAnnouncementLastRead_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `announcement_gid` | uint64 | 1 | `TODO` |
> | `time_posted` | uint32 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_UpdateSteamAnnouncementLastRead_Response`
>
> The `CPlayer_UpdateSteamAnnouncementLastRead_Response` message has no fields.

## Example
`TODO`
