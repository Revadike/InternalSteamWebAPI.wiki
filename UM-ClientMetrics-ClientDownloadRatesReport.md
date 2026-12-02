# POST /um/ClientMetrics/ClientDownloadRatesReport/

Calls the `ClientMetrics.ClientDownloadRatesReport` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ClientDownloadRatesReport/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_DownloadRates_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_DownloadRates_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cell_id` | uint32 | 1 | `TODO` |
> | `stats` | array (object (`CClientMetrics_DownloadRates_Notification_StatsInfo`)) | 2 | A list of `CClientMetrics_DownloadRates_Notification_StatsInfo` objects |
> | `throttling_kbps` | uint32 | 3 | `TODO` |
> | `os_type` | uint32 | 4 | `TODO` |
> | `device_type` | uint32 | 5 | `TODO` |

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
