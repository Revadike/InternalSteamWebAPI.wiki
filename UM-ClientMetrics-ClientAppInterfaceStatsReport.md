# POST /um/ClientMetrics/ClientAppInterfaceStatsReport/

Calls the `ClientMetrics.ClientAppInterfaceStatsReport` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ClientAppInterfaceStatsReport/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_AppInterfaceStats_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_AppInterfaceStats_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `game_id` | uint64 | 1 | `TODO` |
> | `interfaces_created` | array (object (`CClientMetrics_AppInterfaceCreation`)) | 2 | A list of `CClientMetrics_AppInterfaceCreation` objects |
> | `methods_called` | array (object (`CClientMetrics_AppInterfaceMethodCounts`)) | 3 | A list of `CClientMetrics_AppInterfaceMethodCounts` objects |
> | `session_length_seconds` | uint32 | 4 | `TODO` |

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
