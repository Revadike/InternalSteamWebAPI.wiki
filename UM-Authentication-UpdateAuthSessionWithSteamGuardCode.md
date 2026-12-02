# POST /um/Authentication/UpdateAuthSessionWithSteamGuardCode/

Calls the `Authentication.UpdateAuthSessionWithSteamGuardCode` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/UpdateAuthSessionWithSteamGuardCode/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_UpdateAuthSessionWithSteamGuardCode_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_UpdateAuthSessionWithSteamGuardCode_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `steamid` | fixed64 | 2 | The 64-bit SteamID |
> | `code` | string | 3 | `TODO` |
> | `code_type` | int32 | 4 | An enum value |

## Response
> ### 200 OK
>
> **Message**: `CAuthentication_UpdateAuthSessionWithSteamGuardCode_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `agreement_session_url` | string | 7 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
