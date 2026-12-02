# POST /um/Player/SetPerFriendPreferences/

Calls the `Player.SetPerFriendPreferences` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/SetPerFriendPreferences/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_SetPerFriendPreferences_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_SetPerFriendPreferences_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `preferences` | object (`PerFriendPreferences`) | 1 | A `PerFriendPreferences` object |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_SetPerFriendPreferences_Response`
>
> The `CPlayer_SetPerFriendPreferences_Response` message has no fields.

## Example
`TODO`
