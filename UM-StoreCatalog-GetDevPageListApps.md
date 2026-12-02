# GET /um/StoreCatalog/GetDevPageListApps/

Calls the `StoreCatalog.GetDevPageListApps` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCatalog/GetDevPageListApps/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreCatalog_GetDevPageListApps_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecatalog.proto) protobuf message |
>
> **Message**: `CStoreCatalog_GetDevPageListApps_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `clan_account_id` | uint32 | 1 | `TODO` |
> | `listid` | uint64 | 2 | `TODO` |
> | `ignore_dlc` | bool | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreCatalog_GetDevPageListApps_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `apps` | array (object (`CStoreCatalog_GetDevPageListApps_Response_ListApp`)) | 1 | A list of `CStoreCatalog_GetDevPageListApps_Response_ListApp` objects |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
