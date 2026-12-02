# GET /um/FriendsList/GetFriendsList/

Calls the `FriendsList.GetFriendsList` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FriendsList/GetFriendsList/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFriendsList_GetFriendsList_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_friendslist.proto) protobuf message |
>
> **Message**: `CFriendsList_GetFriendsList_Request`
>
> The `CFriendsList_GetFriendsList_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CFriendsList_GetFriendsList_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `friendslist` | object (`CMsgClientFriendsList`) | 1 | A `CMsgClientFriendsList` object |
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
GET https://store.steampowered.com/um/FriendsList/GetFriendsList/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "friendslist": {
        "bincremental": false,
        "friends": [
            {
                "ulfriendid": "76561197960366517",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960371132",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960420697",
                "efriendrelationship": 3
            },
            "..."
        ]
    }
}
```
