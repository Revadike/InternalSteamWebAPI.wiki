# POST /um/Playtest/RequestInvite/

Calls the `Playtest.RequestInvite` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Playtest/RequestInvite/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlaytest_RequestInvite_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_playtest.proto) protobuf message.
>
> **Message**: `CPlaytest_RequestInvite_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `steamid` | fixed64 | 2 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CPlaytest_RequestInvite_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invites_remaining` | int32 | 1 | The number of invites remaining |
> | `status` | int32 | 2 | The status |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
