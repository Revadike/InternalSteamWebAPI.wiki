# GET /um/StoreCuration/GetListDetails/

Calls the `StoreCuration.GetListDetails` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCuration/GetListDetails/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreCuration_GetListDetails_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecuration.proto) protobuf message |
>
> **Message**: `CStoreCuration_GetListDetails_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `listid` | uint64 | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreCuration_GetListDetails_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `list_details` | object (`CStoreCuration_ListDetails`) | 1 | A `CStoreCuration_ListDetails` object |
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
