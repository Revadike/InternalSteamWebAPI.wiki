# POST /um/SteamAwards/GetNominationShareLink/

Calls the `SteamAwards.GetNominationShareLink` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/SteamAwards/GetNominationShareLink/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CSteamAwards_GetNominationShareLink_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_steamawards.proto) protobuf message.
>
> **Message**: `CSteamAwards_GetNominationShareLink_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `generate_new` | bool | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CSteamAwards_GetNominationShareLink_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `code` | fixed64 | 1 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
