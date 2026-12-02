# GET /um/StoreSales/GetUserVotes/

Calls the `StoreSales.GetUserVotes` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreSales/GetUserVotes/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetUserVotes_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storesales.proto) protobuf message |
>
> **Message**: `CStore_GetUserVotes_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sale_appid` | uint32 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetUserVotes_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `user_votes` | array (object (`SteamAwardsUserVote`)) | 1 | A list of `SteamAwardsUserVote` objects |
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
GET https://store.steampowered.com/um/StoreSales/GetUserVotes/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "user_votes": [
        {
            "voteid": 1,
            "appid": 620,
            "communityitemid": "0"
        },
        {
            "voteid": 2,
            "appid": 211820,
            "communityitemid": "0"
        },
        {
            "voteid": 3,
            "appid": 72850,
            "communityitemid": "0"
        },
        "..."
    ]
}
```
