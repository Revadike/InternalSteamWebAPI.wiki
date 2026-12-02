# POST /um/ClientMetrics/ReportClipRange/

Calls the `ClientMetrics.ReportClipRange` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportClipRange/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ClipRange_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ClipRange_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `original_range_method` | int32 | 1 | An enum value |
> | `start` | object (`CClientMetrics_ClipRange_Notification_RelativeRangeEdge`) | 2 | The starting offset |
> | `end` | object (`CClientMetrics_ClipRange_Notification_RelativeRangeEdge`) | 3 | A `CClientMetrics_ClipRange_Notification_RelativeRangeEdge` object |
> | `seconds` | float | 4 | `TODO` |
> | `gameid` | fixed64 | 5 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `NoResponse`
>
> The `NoResponse` message has no fields.

## Example
`TODO`
