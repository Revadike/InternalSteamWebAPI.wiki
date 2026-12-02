# POST /um/Playtest/GetUserStatus/

Calls the `Playtest.GetUserStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Playtest/GetUserStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlaytest_GetUserStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_playtest.proto) protobuf message.
>
> **Message**: `CPlaytest_GetUserStatus_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> **Message**: `CPlaytest_GetUserStatus_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `results` | array (object (`CPlaytest_GetUserStatus_Response_AppStatus`)) | 1 | The results |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/Playtest/GetUserStatus/
Content-Type: application/octet-stream


```
`X-eresult: 1`
```json
{
    "results": [
        {
            "appid": 1015520,
            "status": 3,
            "invites_remaining": 0,
            "time_joined": 1631720591,
            "packageid": 0,
            "invites_sent": 0
        },
        {
            "appid": 1024020,
            "status": 3,
            "invites_remaining": 0,
            "time_joined": 1794416983,
            "packageid": 35220,
            "invites_sent": 0
        },
        {
            "appid": 1378490,
            "status": 3,
            "invites_remaining": 0,
            "time_joined": 1595600054,
            "packageid": 0,
            "invites_sent": 0
        },
        "..."
    ]
}
```
