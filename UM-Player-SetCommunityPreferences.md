# POST /um/Player/SetCommunityPreferences/

Calls the `Player.SetCommunityPreferences` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/SetCommunityPreferences/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_SetCommunityPreferences_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_SetCommunityPreferences_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `preferences` | object (`CPlayer_CommunityPreferences`) | 1 | A `CPlayer_CommunityPreferences` object |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_SetCommunityPreferences_Response`
>
> The `CPlayer_SetCommunityPreferences_Response` message has no fields.

## Example
`TODO`
