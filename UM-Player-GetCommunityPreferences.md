# POST /um/Player/GetCommunityPreferences/

Calls the `Player.GetCommunityPreferences` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetCommunityPreferences/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlayer_GetCommunityPreferences_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message.
>
> **Message**: `CPlayer_GetCommunityPreferences_Request`
>
> The `CPlayer_GetCommunityPreferences_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetCommunityPreferences_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `preferences` | object (`CPlayer_CommunityPreferences`) | 1 | A `CPlayer_CommunityPreferences` object |
> | `content_descriptor_preferences` | object (`UserContentDescriptorPreferences`) | 2 | A `UserContentDescriptorPreferences` object |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/Player/GetCommunityPreferences/
Content-Type: application/octet-stream


```
`X-eresult: 1`
```json
{
    "preferences": {
        "timestamp_updated": 1608842571,
        "parenthesize_nicknames": true,
        "text_filter_setting": 3,
        "text_filter_ignore_friends": true,
        "text_filter_words_revision": 0
    },
    "content_descriptor_preferences": {}
}
```
