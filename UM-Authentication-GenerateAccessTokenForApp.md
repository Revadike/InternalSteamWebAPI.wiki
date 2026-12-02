# POST /um/Authentication/GenerateAccessTokenForApp/

Calls the `Authentication.GenerateAccessTokenForApp` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/GenerateAccessTokenForApp/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_AccessToken_GenerateForApp_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_AccessToken_GenerateForApp_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `refresh_token` | string | 1 | `TODO` |
> | `steamid` | fixed64 | 2 | The 64-bit SteamID |
> | `renewal_type` | int32 | 3 | An enum value |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_AccessToken_GenerateForApp_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `access_token` | string | 1 | `TODO` |
> | `refresh_token` | string | 2 | `TODO` |

## Example
`TODO`
