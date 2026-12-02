# GET /um/PartnerStoreBrowse/GetItems/

Calls the `PartnerStoreBrowse.GetItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/PartnerStoreBrowse/GetItems/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPartnerStoreBrowse_GetItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_partnerstorebrowse.proto) protobuf message |
>
> **Message**: `CPartnerStoreBrowse_GetItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `getitems_request` | object (`CStoreBrowse_GetItems_Request`) | 1 | A `CStoreBrowse_GetItems_Request` object |
> | `include_unpublished` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `store_items` | array (object (`StoreItem`)) | 1 | The store items |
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
