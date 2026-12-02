# POST /um/Community/PostCommentToThread/

Calls the `Community.PostCommentToThread` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/PostCommentToThread/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_PostCommentToThread_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_PostCommentToThread_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `comment_thread_type` | int32 | 2 | An enum value |
> | `gidfeature` | fixed64 | 3 | `TODO` |
> | `gidfeature2` | fixed64 | 4 | `TODO` |
> | `text` | string | 6 | `TODO` |
> | `gidparentcomment` | fixed64 | 7 | `TODO` |
> | `suppress_notifications` | bool | 8 | `TODO` |
> | `is_report` | bool | 9 | `TODO` |
> | `start_hidden` | bool | 10 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_PostCommentToThread_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidcomment` | fixed64 | 1 | `TODO` |
> | `commentthreadid` | fixed64 | 2 | `TODO` |
> | `count` | int32 | 3 | The number of items |
> | `upvotes` | int32 | 4 | `TODO` |

## Example
`TODO`
