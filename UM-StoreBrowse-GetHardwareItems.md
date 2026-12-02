# GET /um/StoreBrowse/GetHardwareItems/

Calls the `StoreBrowse.GetHardwareItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetHardwareItems/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetHardwareItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetHardwareItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `packageid` | array (uint32) | 1 | The package ID |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetHardwareItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `details` | array (object (`CHardwarePackageDetails`)) | 1 | A list of `CHardwarePackageDetails` objects |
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
