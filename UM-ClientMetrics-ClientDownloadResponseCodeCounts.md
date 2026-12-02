# POST /um/ClientMetrics/ClientDownloadResponseCodeCounts/

Calls the `ClientMetrics.ClientDownloadResponseCodeCounts` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ClientDownloadResponseCodeCounts/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ContentDownloadResponse_Counts_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ContentDownloadResponse_Counts_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cell_id` | uint32 | 1 | `TODO` |
> | `data` | object (`CClientMetrics_ContentDownloadResponse_Hosts`) | 2 | A `CClientMetrics_ContentDownloadResponse_Hosts` object |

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
