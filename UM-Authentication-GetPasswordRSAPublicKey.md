# GET /um/Authentication/GetPasswordRSAPublicKey/

Calls the `Authentication.GetPasswordRSAPublicKey` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/GetPasswordRSAPublicKey/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAuthentication_GetPasswordRSAPublicKey_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message |
>
> **Message**: `CAuthentication_GetPasswordRSAPublicKey_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `account_name` | string | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAuthentication_GetPasswordRSAPublicKey_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `publickey_mod` | string | 1 | `TODO` |
> | `publickey_exp` | string | 2 | `TODO` |
> | `timestamp` | uint64 | 3 | `TODO` |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
