# POST /um/ClientMetrics/ClientContentValidationReport/

Calls the `ClientMetrics.ClientContentValidationReport` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ClientContentValidationReport/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_ContentValidation_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_ContentValidation_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `validation_result` | int32 | 1 | `TODO` |
> | `app_id` | uint32 | 2 | `TODO` |
> | `staged_files` | bool | 3 | `TODO` |
> | `user_initiated` | bool | 4 | `TODO` |
> | `early_out` | bool | 5 | `TODO` |
> | `chunks_scanned` | uint32 | 6 | `TODO` |
> | `chunks_corrupt` | uint32 | 7 | `TODO` |
> | `bytes_scanned` | uint64 | 8 | `TODO` |
> | `chunk_bytes_corrupt` | uint64 | 9 | `TODO` |
> | `total_file_size_corrupt` | uint64 | 10 | `TODO` |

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
