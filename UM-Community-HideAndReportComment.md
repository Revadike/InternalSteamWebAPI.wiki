# POST /um/Community/HideAndReportComment/

Calls the `Community.HideAndReportComment` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/HideAndReportComment/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_HideAndReportComment_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_HideAndReportComment_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidfeature` | uint64 | 1 | `TODO` |
> | `gidfeature2` | uint64 | 2 | `TODO` |
> | `gidcomment` | uint64 | 3 | `TODO` |
> | `steamid` | fixed64 | 4 | The 64-bit SteamID |
> | `commentthreadtype` | string | 5 | `TODO` |
> | `hide` | bool | 6 | `TODO` |
> | `report_reason` | int32 | 7 | An enum value |
> | `report_text` | string | 8 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_HideAndReportComment_Response`
>
> The `CCommunity_HideAndReportComment_Response` message has no fields.

## Example
`TODO`
