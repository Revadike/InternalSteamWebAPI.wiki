# GET /um/ClientComm/GetClientAppList/

Calls the `ClientComm.GetClientAppList` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/GetClientAppList/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CClientComm_GetClientAppList_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message |
>
> **Message**: `CClientComm_GetClientAppList_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `fields` | string | 1 | `TODO` |
> | `filters` | string | 2 | The filters |
> | `client_instanceid` | uint64 | 3 | `TODO` |
> | `include_client_info` | bool | 4 | `TODO` |
> | `language` | string | 5 | The language (e.g. `english`) |
> | `filter_appids` | array (uint32) | 6 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CClientComm_GetClientAppList_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `bytes_available` | uint64 | 1 | `TODO` |
> | `apps` | array (object (`CClientComm_GetClientAppList_Response_AppData`)) | 2 | A list of `CClientComm_GetClientAppList_Response_AppData` objects |
> | `client_info` | object (`CClientComm_ClientData`) | 3 | A `CClientComm_ClientData` object |
> | `refetch_interval_sec_full` | uint32 | 4 | `TODO` |
> | `refetch_interval_sec_changing` | uint32 | 5 | `TODO` |
> | `refetch_interval_sec_updating` | uint32 | 6 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
