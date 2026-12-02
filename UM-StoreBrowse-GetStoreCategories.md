# GET /um/StoreBrowse/GetStoreCategories/

Calls the `StoreBrowse.GetStoreCategories` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetStoreCategories/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetStoreCategories_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetStoreCategories_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | string | 1 | The language (e.g. `english`) |
> | `elanguage` | int32 | 2 | The numeric language code |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetStoreCategories_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categories` | array (object (`CStoreBrowse_GetStoreCategories_Response_Category`)) | 1 | The category IDs |

## Example
`TODO`
