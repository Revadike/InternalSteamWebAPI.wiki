# GET /um/Player/GetRecentPlaytimeSessionsForChild/

Calls the `Player.GetRecentPlaytimeSessionsForChild` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetRecentPlaytimeSessionsForChild/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetRecentPlaytimeSessionsForChild_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetRecentPlaytimeSessionsForChild_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetRecentPlaytimeSessionsForChild_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sessions` | array (object (`CPlayer_GetRecentPlaytimeSessionsForChild_Response_PlaytimeSession`)) | 1 | A list of `CPlayer_GetRecentPlaytimeSessionsForChild_Response_PlaytimeSession` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
