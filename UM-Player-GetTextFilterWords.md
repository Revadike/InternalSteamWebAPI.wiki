# POST /um/Player/GetTextFilterWords/

Calls the `Player.GetTextFilterWords` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetTextFilterWords/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_GetTextFilterWords_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_GetTextFilterWords_Request`
>
> The `CPlayer_GetTextFilterWords_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetTextFilterWords_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `words` | object (`CPlayer_TextFilterWords`) | 1 | A `CPlayer_TextFilterWords` object |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/Player/GetTextFilterWords/
Content-Type: application/octet-stream


```
`X-eresult: 1`
```json
{
    "words": {
        "text_filter_words_revision": 0
    }
}
```
