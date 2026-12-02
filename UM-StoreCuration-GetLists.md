# GET /um/StoreCuration/GetLists/

Calls the `StoreCuration.GetLists` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCuration/GetLists/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreCuration_GetLists_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecuration.proto) protobuf message |
>
> **Message**: `CStoreCuration_GetLists_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `list_state` | int32 | 2 | An enum value |
> | `start` | uint32 | 3 | The starting offset |
> | `count` | uint32 | 4 | The number of items |
> | `return_total_only` | bool | 5 | `TODO` |
> | `return_metadata_only` | bool | 6 | `TODO` |
> | `max_apps` | int32 | 7 | `TODO` |
> | `sale_clan_event_gid` | fixed64 | 8 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreCuration_GetLists_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `list_details` | array (object (`CStoreCuration_ListDetails`)) | 1 | A list of `CStoreCuration_ListDetails` objects |
> | `total` | uint32 | 2 | `TODO` |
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
