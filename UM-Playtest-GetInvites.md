# POST /um/Playtest/GetInvites/

Calls the `Playtest.GetInvites` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Playtest/GetInvites/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlaytest_GetInvites_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_playtest.proto) protobuf message.
>
> **Message**: `CPlaytest_GetInvites_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invite_id` | uint64 | 1 | The invite ID |

## Response
> ### 200 OK
>
> **Message**: `CPlaytest_GetInvites_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invites` | array (object (`CPlaytest_GetInvites_Response_Invite`)) | 1 | A list of `CPlaytest_GetInvites_Response_Invite` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/Playtest/GetInvites/
Content-Type: application/octet-stream


```
`X-eresult: 1`
```json
{
    "invites": [
        {
            "invite_id": "3543741303",
            "appid": 2772540,
            "steamid_inviter": "76561198155124847",
            "status": 3,
            "time_created": 1796126765,
            "app_name": "RoRX Playtest"
        },
        {
            "invite_id": "363554959",
            "appid": 4891160,
            "steamid_inviter": "76561198020746864",
            "status": 3,
            "time_created": 1796100137,
            "app_name": "Solrend Playtest"
        },
        {
            "invite_id": "3872088166",
            "appid": 4965300,
            "steamid_inviter": "76561198073355162",
            "status": 3,
            "time_created": 1796171059,
            "app_name": "Assembly Run Playtest"
        },
        "..."
    ]
}
```
