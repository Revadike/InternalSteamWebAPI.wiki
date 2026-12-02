# POST /um/Authentication/RevokeRefreshToken/

Calls the `Authentication.RevokeRefreshToken` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/RevokeRefreshToken/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_RefreshToken_Revoke_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_RefreshToken_Revoke_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `token_id` | fixed64 | 1 | `TODO` |
> | `steamid` | fixed64 | 2 | The 64-bit SteamID |
> | `revoke_action` | int32 | 3 | An enum value |
> | `signature` | bytes | 4 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_RefreshToken_Revoke_Response`
>
> The `CAuthentication_RefreshToken_Revoke_Response` message has no fields.

## Example
`TODO`
