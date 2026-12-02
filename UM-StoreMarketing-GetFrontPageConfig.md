# GET /um/StoreMarketing/GetFrontPageConfig/

Calls the `StoreMarketing.GetFrontPageConfig` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreMarketing/GetFrontPageConfig/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreMarketing_GetFrontPageConfig_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storemarketing.proto) protobuf message |
>
> **Message**: `CStoreMarketing_GetFrontPageConfig_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 2 | The data to include in the response |
> | `user_platform` | string | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreMarketing_GetFrontPageConfig_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cluster` | object (`CStorePageCluster`) | 1 | A `CStorePageCluster` object |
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
