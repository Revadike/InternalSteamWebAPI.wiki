# GET /um/StoreCatalog/GetDevPageLinks/

Calls the `StoreCatalog.GetDevPageLinks` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCatalog/GetDevPageLinks/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreCatalog_GetDevPageLinks_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecatalog.proto) protobuf message |
>
> **Message**: `CStoreCatalog_GetDevPageLinks_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreCatalog_GetDevPageLinks_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `links` | array (object (`CDeveloperPageLink`)) | 1 | A list of `CDeveloperPageLink` objects |

## Example
`TODO`
