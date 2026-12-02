# POST /um/Community/GetCommentThread/

Calls the `Community.GetCommentThread` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetCommentThread/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_GetCommentThread_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_GetCommentThread_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `comment_thread_type` | int32 | 2 | An enum value |
> | `gidfeature` | fixed64 | 3 | `TODO` |
> | `gidfeature2` | fixed64 | 4 | `TODO` |
> | `commentthreadid` | fixed64 | 5 | `TODO` |
> | `start` | int32 | 6 | The starting offset |
> | `count` | int32 | 7 | The number of items |
> | `upvoters` | int32 | 8 | `TODO` |
> | `include_deleted` | bool | 9 | `TODO` |
> | `gidcomment` | fixed64 | 10 | `TODO` |
> | `time_oldest` | uint32 | 11 | `TODO` |
> | `oldest_first` | bool | 12 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetCommentThread_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `comments` | array (object (`CCommunity_Comment`)) | 1 | A list of `CCommunity_Comment` objects |
> | `deleted_comments` | array (object (`CCommunity_Comment`)) | 2 | A list of `CCommunity_Comment` objects |
> | `steamid` | fixed64 | 3 | The 64-bit SteamID |
> | `commentthreadid` | fixed64 | 4 | `TODO` |
> | `start` | int32 | 5 | The starting offset |
> | `count` | int32 | 6 | The number of items |
> | `total_count` | int32 | 7 | `TODO` |
> | `upvotes` | int32 | 8 | `TODO` |
> | `upvoters` | array (uint32) | 9 | `TODO` |
> | `user_subscribed` | bool | 10 | `TODO` |
> | `user_upvoted` | bool | 11 | `TODO` |
> | `answer_commentid` | fixed64 | 12 | `TODO` |
> | `answer_actor` | uint32 | 13 | `TODO` |
> | `answer_actor_rank` | int32 | 14 | `TODO` |
> | `can_post` | bool | 15 | `TODO` |
> | `comment_thread_type` | uint32 | 16 | `TODO` |
> | `gidfeature` | fixed64 | 17 | `TODO` |
> | `gidfeature2` | fixed64 | 18 | `TODO` |

## Example
`TODO`
