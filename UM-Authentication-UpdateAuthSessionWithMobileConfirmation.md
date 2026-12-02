# POST /um/Authentication/UpdateAuthSessionWithMobileConfirmation/

Calls the `Authentication.UpdateAuthSessionWithMobileConfirmation` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/UpdateAuthSessionWithMobileConfirmation/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_UpdateAuthSessionWithMobileConfirmation_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_UpdateAuthSessionWithMobileConfirmation_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `version` | int32 | 1 | `TODO` |
> | `client_id` | uint64 | 2 | `TODO` |
> | `steamid` | fixed64 | 3 | The 64-bit SteamID |
> | `signature` | bytes | 4 | `TODO` |
> | `confirm` | bool | 5 | `TODO` |
> | `persistence` | int32 | 6 | An enum value |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_UpdateAuthSessionWithMobileConfirmation_Response`
>
> The `CAuthentication_UpdateAuthSessionWithMobileConfirmation_Response` message has no fields.

## Example
`TODO`
