# GET /um/StoreBrowse/GetDLCForAppsSolr/

Calls the `StoreBrowse.GetDLCForAppsSolr` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetDLCForAppsSolr/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetDLCForAppsSolr_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetDLCForAppsSolr_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `appids` | array (uint32) | 2 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `flavor` | string | 3 | `TODO` |
> | `count` | uint32 | 4 | The number of items |
> | `store_page_filter` | object (`CStorePageFilter`) | 5 | A `CStorePageFilter` object |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetDLCForAppsSolr_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `dlc_lists` | array (object (`CStoreBrowse_GetDLCForAppsSolr_Response_DLCList`)) | 1 | A list of `CStoreBrowse_GetDLCForAppsSolr_Response_DLCList` objects |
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
