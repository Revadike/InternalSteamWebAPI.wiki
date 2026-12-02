# POST /um/Community/SanctionComment/

Calls the `Community.SanctionComment` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/SanctionComment/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_SanctionComment_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_SanctionComment_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `comment_thread_id` | fixed64 | 2 | `TODO` |
> | `gidcomment` | fixed64 | 3 | `TODO` |
> | `reason` | int32 | 4 | An enum value |
> | `note` | string | 5 | `TODO` |
> | `sanctions` | array (object (`CCommunity_SanctionComment_Request_Sanction`)) | 6 | A list of `CCommunity_SanctionComment_Request_Sanction` objects |
> | `skip_lock` | bool | 7 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_SanctionComment_Response`
>
> The `CCommunity_SanctionComment_Response` message has no fields.

## Example
`TODO`
