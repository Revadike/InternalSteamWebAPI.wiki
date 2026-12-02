# GET /um/AuthenticationSupport/QueryRefreshTokensByAccount/

Calls the `AuthenticationSupport.QueryRefreshTokensByAccount` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AuthenticationSupport/QueryRefreshTokensByAccount/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAuthenticationSupport_QueryRefreshTokensByAccount_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authenticationsupport.proto) protobuf message |
>
> **Message**: `CAuthenticationSupport_QueryRefreshTokensByAccount_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `include_revoked_tokens` | bool | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthenticationSupport_QueryRefreshTokensByAccount_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `refresh_tokens` | array (object (`CSupportRefreshTokenDescription`)) | 1 | A list of `CSupportRefreshTokenDescription` objects |
> | `last_token_reset` | int32 | 2 | `TODO` |

## Example
`TODO`
