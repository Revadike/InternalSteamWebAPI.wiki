# POST /um/Player/SetEquippedProfileItemFlags/

Calls the `Player.SetEquippedProfileItemFlags` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/SetEquippedProfileItemFlags/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_SetEquippedProfileItemFlags_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_SetEquippedProfileItemFlags_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `communityitemid` | uint64 | 1 | `TODO` |
> | `flags` | uint32 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_SetEquippedProfileItemFlags_Response`
>
> The `CPlayer_SetEquippedProfileItemFlags_Response` message has no fields.

## Example
`TODO`
