# POST /um/Community/GetClanAnnouncementVoteForUser/

Calls the `Community.GetClanAnnouncementVoteForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetClanAnnouncementVoteForUser/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_GetClanAnnouncementVoteForUser_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_GetClanAnnouncementVoteForUser_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `announcementid` | uint64 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CCommunity_GetClanAnnouncementVoteForUser_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `voted_up` | bool | 1 | `TODO` |
> | `voted_down` | bool | 2 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
