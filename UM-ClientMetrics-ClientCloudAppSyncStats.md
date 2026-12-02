# POST /um/ClientMetrics/ClientCloudAppSyncStats/

Calls the `ClientMetrics.ClientCloudAppSyncStats` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientMetrics/ClientCloudAppSyncStats/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientMetrics_CloudAppSyncStats_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientmetrics.proto) protobuf message.
>
> **Message**: `CClientMetrics_CloudAppSyncStats_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `app_id` | uint32 | 1 | `TODO` |
> | `platform_type` | uint32 | 2 | `TODO` |
> | `preload` | bool | 3 | `TODO` |
> | `blocking_app_launch` | bool | 4 | `TODO` |
> | `files_uploaded` | uint32 | 5 | `TODO` |
> | `files_downloaded` | uint32 | 6 | `TODO` |
> | `files_deleted` | uint32 | 7 | `TODO` |
> | `bytes_uploaded` | uint64 | 8 | `TODO` |
> | `bytes_downloaded` | uint64 | 9 | `TODO` |
> | `microsec_total` | uint64 | 10 | `TODO` |
> | `microsec_init_caches` | uint64 | 11 | `TODO` |
> | `microsec_validate_state` | uint64 | 12 | `TODO` |
> | `microsec_ac_launch` | uint64 | 13 | `TODO` |
> | `microsec_ac_prep_user_files` | uint64 | 14 | `TODO` |
> | `microsec_ac_exit` | uint64 | 15 | `TODO` |
> | `microsec_build_sync_list` | uint64 | 16 | `TODO` |
> | `microsec_delete_files` | uint64 | 17 | `TODO` |
> | `microsec_download_files` | uint64 | 18 | `TODO` |
> | `microsec_upload_files` | uint64 | 19 | `TODO` |
> | `hardware_type` | uint32 | 20 | `TODO` |
> | `files_managed` | uint32 | 21 | `TODO` |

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
