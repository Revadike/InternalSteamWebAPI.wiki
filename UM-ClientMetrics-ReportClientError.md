# POST /um/ClientMetrics/ReportClientError/

Calls the `ClientMetrics.ReportClientError` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ReportClientError/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ReportClientError_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ReportClientError_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `product` | string | 1 | `TODO` |
> | `version` | string | 2 | `TODO` |
> | `errors` | array (object (`CClientMetrics_ReportClientError_Notification_Error`)) | 3 | A list of `CClientMetrics_ReportClientError_Notification_Error` objects |
> | `tags` | array (string) | 4 | The tags |

## Response
> ### 200 OK
>
> **Message**: `NoResponse`
>
> The `NoResponse` message has no fields.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
