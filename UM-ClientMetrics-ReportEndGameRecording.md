# POST /um/ClientMetrics/ReportEndGameRecording/

Calls the `ClientMetrics.ReportEndGameRecording` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportEndGameRecording/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_EndGameRecording_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_EndGameRecording_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `recording_type` | int32 | 1 | An enum value |
> | `seconds` | float | 2 | `TODO` |
> | `bytes` | uint64 | 3 | `TODO` |
> | `gameid` | fixed64 | 4 | `TODO` |
> | `instant_clip` | bool | 5 | `TODO` |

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
