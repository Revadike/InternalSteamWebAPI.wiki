# POST /um/Community/GetCommentThreadRatings/

Calls the `Community.GetCommentThreadRatings` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetCommentThreadRatings/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_GetCommentThreadRatings_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_GetCommentThreadRatings_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `commentthreadtype` | string | 1 | `TODO` |
> | `steamid` | uint64 | 2 | The 64-bit SteamID |
> | `gidfeature` | uint64 | 3 | `TODO` |
> | `gidfeature2` | uint64 | 4 | `TODO` |
> | `gidcomment` | uint64 | 5 | `TODO` |
> | `max_results` | uint32 | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetCommentThreadRatings_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `commentthreadid` | uint64 | 1 | `TODO` |
> | `gidcomment` | uint64 | 2 | `TODO` |
> | `upvotes` | uint32 | 3 | `TODO` |
> | `has_upvoted` | bool | 4 | `TODO` |
> | `upvoter_accountids` | array (uint32) | 5 | `TODO` |

## Example
`TODO`
