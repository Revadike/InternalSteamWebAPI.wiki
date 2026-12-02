# POST /um/Authentication/RevokeToken/

Calls the `Authentication.RevokeToken` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/RevokeToken/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_Token_Revoke_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_Token_Revoke_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `token` | string | 1 | `TODO` |
> | `revoke_action` | int32 | 2 | An enum value |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_Token_Revoke_Response`
>
> The `CAuthentication_Token_Revoke_Response` message has no fields.

## Example
`TODO`
