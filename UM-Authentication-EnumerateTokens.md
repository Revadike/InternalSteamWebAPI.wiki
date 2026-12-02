# POST /um/Authentication/EnumerateTokens/

Calls the `Authentication.EnumerateTokens` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/EnumerateTokens/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_RefreshToken_Enumerate_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_RefreshToken_Enumerate_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `include_revoked` | bool | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_RefreshToken_Enumerate_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `refresh_tokens` | array (object (`CAuthentication_RefreshToken_Enumerate_Response_RefreshTokenDescription`)) | 1 | A list of `CAuthentication_RefreshToken_Enumerate_Response_RefreshTokenDescription` objects |
> | `requesting_token` | fixed64 | 2 | `TODO` |

## Example
`TODO`
