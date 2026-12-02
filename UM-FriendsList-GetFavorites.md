# GET /um/FriendsList/GetFavorites/

Calls the `FriendsList.GetFavorites` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FriendsList/GetFavorites/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFriendsList_GetFavorites_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_friendslist.proto) protobuf message |
>
> **Message**: `CFriendsList_GetFavorites_Request`
>
> The `CFriendsList_GetFavorites_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CFriendsList_GetFavorites_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `favorites` | array (object (`CFriendsListFavoriteEntry`)) | 1 | A list of `CFriendsListFavoriteEntry` objects |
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
GET https://store.steampowered.com/um/FriendsList/GetFavorites/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "favorites": [
        {
            "accountid": 96340586
        },
        {
            "accountid": 38705360
        },
        {
            "accountid": 289143140
        },
        "..."
    ]
}
```
