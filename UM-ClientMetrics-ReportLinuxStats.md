# POST /um/ClientMetrics/ReportLinuxStats/

Calls the `ClientMetrics.ReportLinuxStats` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportLinuxStats/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ReportLinuxStats_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ReportLinuxStats_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `glibc_version_major` | int32 | 1 | `TODO` |
> | `glibc_version_minor` | int32 | 2 | `TODO` |
> | `account_type` | int32 | 3 | `TODO` |
> | `launcher_type` | int32 | 4 | `TODO` |
> | `game_server_appid` | int32 | 5 | `TODO` |
> | `process_name` | string | 6 | `TODO` |
> | `kernel_version_major` | int32 | 7 | `TODO` |
> | `kernel_version_minor` | int32 | 8 | `TODO` |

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
