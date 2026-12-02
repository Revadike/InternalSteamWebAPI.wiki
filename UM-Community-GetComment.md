# GET /um/Community/GetComment/

Calls the `Community.GetComment` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetComment/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCommunity_GetComment_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message |
>
> **Message**: `CCommunity_GetComment_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `comment_thread_type` | int32 | 2 | An enum value |
> | `gidfeature` | fixed64 | 3 | `TODO` |
> | `gidfeature2` | fixed64 | 4 | `TODO` |
> | `gidcomment` | fixed64 | 5 | `TODO` |
> | `comment_thread_id` | fixed64 | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetComment_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `comment` | object (`CCommunity_Comment`) | 1 | A `CCommunity_Comment` object |
> | `comment_thread_type` | int32 | 2 | An enum value |
> | `gidfeature` | fixed64 | 3 | `TODO` |
> | `gidfeature2` | fixed64 | 4 | `TODO` |

## Example
`TODO`
