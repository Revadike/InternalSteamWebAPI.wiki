# GET /um/Authentication/GetAuthSessionsForAccount/

Calls the `Authentication.GetAuthSessionsForAccount` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/GetAuthSessionsForAccount/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAuthentication_GetAuthSessionsForAccount_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message |
>
> **Message**: `CAuthentication_GetAuthSessionsForAccount_Request`
>
> The `CAuthentication_GetAuthSessionsForAccount_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_GetAuthSessionsForAccount_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_ids` | array (uint64) | 1 | `TODO` |

## Example
`TODO`
