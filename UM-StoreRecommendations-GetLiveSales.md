# GET /um/StoreRecommendations/GetLiveSales/

Calls the `StoreRecommendations.GetLiveSales` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreRecommendations/GetLiveSales/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreRecommendations_GetLiveSales_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storerecommendations.proto) protobuf message |
>
> **Message**: `CStoreRecommendations_GetLiveSales_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `start` | uint32 | 1 | The starting offset |
> | `count` | uint32 | 2 | The number of items |

## Response
> ### 200 OK
>
> **Message**: `CStoreRecommendations_GetLiveSales_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sales` | array (object (`CStoreRecommendations_GetLiveSales_Response_Sale`)) | 1 | A list of `CStoreRecommendations_GetLiveSales_Response_Sale` objects |
> | `total_count` | uint32 | 2 | `TODO` |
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
