# POST /um/ClientMetrics/ReportClientArgs/

Calls the `ClientMetrics.ReportClientArgs` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportClientArgs/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ReportClientArgs_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ReportClientArgs_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_args` | array (string) | 1 | `TODO` |
> | `gpu_webview_regkey_disabled` | bool | 2 | `TODO` |
> | `suppress_gpu_chrome` | bool | 3 | `TODO` |
> | `browser_not_supported` | bool | 4 | `TODO` |
> | `hw_accel_video_regkey_disabled` | bool | 5 | `TODO` |
> | `mini_mode_enabled` | bool | 6 | `TODO` |
> | `fps_counter_enabled` | bool | 7 | `TODO` |
> | `library_low_bandwidth_mode_enabled` | bool | 8 | `TODO` |
> | `library_low_perf_mode_enabled` | bool | 9 | `TODO` |
> | `gr_mode` | int32 | 10 | An enum value |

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
