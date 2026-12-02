# GET /um/StoreCatalog/GetDevPagesForPartner/

Calls the `StoreCatalog.GetDevPagesForPartner` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCatalog/GetDevPagesForPartner/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreCatalog_GetDevPagesForPartner_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecatalog.proto) protobuf message |
>
> **Message**: `CStoreCatalog_GetDevPagesForPartner_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `partnerid` | uint32 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreCatalog_GetDevPagesForPartner_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `results` | array (object (`CStoreCatalog_GetDevPagesForPartner_Response_CDevPageInfo`)) | 1 | The results |

## Example
`TODO`
