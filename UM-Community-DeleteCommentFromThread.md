# POST /um/Community/DeleteCommentFromThread/

Calls the `Community.DeleteCommentFromThread` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/DeleteCommentFromThread/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_DeleteCommentFromThread_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_DeleteCommentFromThread_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `comment_thread_type` | int32 | 2 | An enum value |
> | `gidfeature` | fixed64 | 3 | `TODO` |
> | `gidfeature2` | fixed64 | 4 | `TODO` |
> | `gidcomment` | fixed64 | 5 | `TODO` |
> | `undelete` | bool | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_DeleteCommentFromThread_Response`
>
> The `CCommunity_DeleteCommentFromThread_Response` message has no fields.

## Example
`TODO`
