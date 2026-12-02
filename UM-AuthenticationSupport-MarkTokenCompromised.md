# POST /um/AuthenticationSupport/MarkTokenCompromised/

Calls the `AuthenticationSupport.MarkTokenCompromised` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AuthenticationSupport/MarkTokenCompromised/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthenticationSupport_MarkTokenCompromised_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authenticationsupport.proto) protobuf message.
>
> **Message**: `CAuthenticationSupport_MarkTokenCompromised_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `token_id` | fixed64 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthenticationSupport_MarkTokenCompromised_Response`
>
> The `CAuthenticationSupport_MarkTokenCompromised_Response` message has no fields.

## Example
`TODO`
