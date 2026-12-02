# POST /um/Community/RateCommentThread/

Calls the `Community.RateCommentThread` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/RateCommentThread/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_RateCommentThread_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_RateCommentThread_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `commentthreadtype` | string | 1 | `TODO` |
> | `steamid` | uint64 | 2 | The 64-bit SteamID |
> | `gidfeature` | uint64 | 3 | `TODO` |
> | `gidfeature2` | uint64 | 4 | `TODO` |
> | `gidcomment` | uint64 | 5 | `TODO` |
> | `rate_up` | bool | 6 | `TODO` |
> | `suppress_notifications` | bool | 7 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_RateCommentThread_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidcomment` | uint64 | 1 | `TODO` |
> | `commentthreadid` | uint64 | 2 | `TODO` |
> | `count` | uint32 | 3 | The number of items |
> | `upvotes` | uint32 | 4 | `TODO` |
> | `has_upvoted` | bool | 5 | `TODO` |

## Example
`TODO`
