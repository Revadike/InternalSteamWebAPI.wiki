# GET /um/Player/GetNicknameList/

Calls the `Player.GetNicknameList` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetNicknameList/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetNicknameList_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetNicknameList_Request`
>
> The `CPlayer_GetNicknameList_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetNicknameList_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `nicknames` | array (object (`CPlayer_GetNicknameList_Response_PlayerNickname`)) | 1 | A list of `CPlayer_GetNicknameList_Response_PlayerNickname` objects |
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
```http
GET https://store.steampowered.com/um/Player/GetNicknameList/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "nicknames": [
        {
            "accountid": 154969,
            "nickname": "Kortal"
        },
        {
            "accountid": 2024835,
            "nickname": "NL"
        },
        {
            "accountid": 2091758,
            "nickname": "NL"
        },
        "..."
    ]
}
```
