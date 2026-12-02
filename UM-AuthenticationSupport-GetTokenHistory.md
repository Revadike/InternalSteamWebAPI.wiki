# GET /um/AuthenticationSupport/GetTokenHistory/

Calls the `AuthenticationSupport.GetTokenHistory` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AuthenticationSupport/GetTokenHistory/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAuthenticationSupport_GetTokenHistory_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authenticationsupport.proto) protobuf message |
>
> **Message**: `CAuthenticationSupport_GetTokenHistory_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `token_id` | fixed64 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthenticationSupport_GetTokenHistory_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `history` | array (object (`CSupportRefreshTokenAudit`)) | 1 | A list of `CSupportRefreshTokenAudit` objects |

## Example
`TODO`
