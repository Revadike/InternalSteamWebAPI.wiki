# POST /um/CommentModeration/UpdateCommentReportState/

Calls the `CommentModeration.UpdateCommentReportState` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/CommentModeration/UpdateCommentReportState/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommentModeration_UpdateCommentReportState_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_commentmoderation.proto) protobuf message.
>
> **Message**: `CCommentModeration_UpdateCommentReportState_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `resolve` | bool | 1 | `TODO` |
> | `reportid` | uint64 | 2 | `TODO` |
> | `report_action` | int32 | 3 | An enum value |
> | `gidcomment` | fixed64 | 4 | `TODO` |
> | `commentthreadtype` | string | 5 | `TODO` |
> | `steamid` | fixed64 | 6 | The 64-bit SteamID |
> | `gidfeature` | uint64 | 7 | `TODO` |
> | `gidfeature2` | uint64 | 8 | `TODO` |
> | `classification` | object (`CommentClassification`) | 9 | A `CommentClassification` object |
> | `reason` | uint32 | 10 | `TODO` |
> | `comment_thread_id` | uint64 | 11 | `TODO` |
> | `sanctions` | array (object (`CCommentModeration_UpdateCommentReportState_Request_Sanction`)) | 12 | A list of `CCommentModeration_UpdateCommentReportState_Request_Sanction` objects |
> | `note` | string | 13 | `TODO` |
> | `skip_lock` | bool | 14 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommentModeration_UpdateCommentReportState_Response`
>
> The `CCommentModeration_UpdateCommentReportState_Response` message has no fields.

## Example
`TODO`
