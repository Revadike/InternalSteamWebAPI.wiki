# POST /um/Playtest/GetInviteHistory/

Calls the `Playtest.GetInviteHistory` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Playtest/GetInviteHistory/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlaytest_GetInviteHistory_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_playtest.proto) protobuf message.
>
> **Message**: `CPlaytest_GetInviteHistory_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `limit` | uint32 | 1 | The maximum number of items to return |
> | `time_before` | uint32 | 2 | Unix timestamp to limit the results to items created before |

## Response
> ### 200 OK
>
> **Message**: `CPlaytest_GetInviteHistory_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invites` | array (object (`CPlaytest_GetInviteHistory_Response_Invite`)) | 1 | A list of `CPlaytest_GetInviteHistory_Response_Invite` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/Playtest/GetInviteHistory/
Content-Type: application/octet-stream

08 19
```
```json
{
    "limit": 25
}
```
`X-eresult: 1`
```json
{
    "invites": [
        {
            "appid": 4965300,
            "steamid_invited": "76561198102767019",
            "time_created": 1796207464,
            "app_name": "Assembly Run Playtest"
        },
        {
            "appid": 5605780,
            "steamid_invited": "76561197963251851",
            "time_created": 1796119544,
            "app_name": "Tavar Playtest"
        },
        {
            "appid": 4891160,
            "steamid_invited": "76561197963251851",
            "time_created": 1796119542,
            "app_name": "Solrend Playtest"
        },
        "..."
    ]
}
```
