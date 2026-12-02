# POST /um/Clan/RespondToClanInvite/

Calls the `Clan.RespondToClanInvite` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Clan/RespondToClanInvite/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClan_RespondToClanInvite_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clan.proto) protobuf message.
>
> **Message**: `CClan_RespondToClanInvite_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `accept` | bool | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CClan_RespondToClanInvite_Response`
>
> The `CClan_RespondToClanInvite_Response` message has no fields.

## Example
`TODO`
