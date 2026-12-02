# POST /um/ClientMetrics/ReportAccessibilitySettings/

Calls the `ClientMetrics.ReportAccessibilitySettings` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportAccessibilitySettings/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ReportAccessibilitySettings_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ReportAccessibilitySettings_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `accessibility_desktop_ui_scale` | float | 1 | `TODO` |
> | `accessibility_screen_reader_enabled` | bool | 2 | `TODO` |
> | `accessibility_high_contrast_mode` | bool | 3 | `TODO` |
> | `accessibility_reduce_motion` | bool | 4 | `TODO` |
> | `accessibility_color_filter_name` | string | 5 | `TODO` |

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
