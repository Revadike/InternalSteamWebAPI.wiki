# GET /um/StoreRecommendations/GetPackagePurchaseRecommendations/

Calls the `StoreRecommendations.GetPackagePurchaseRecommendations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreRecommendations/GetPackagePurchaseRecommendations/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreRecommendations_GetPackagePurchaseRecommendations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storerecommendations.proto) protobuf message |
>
> **Message**: `CStoreRecommendations_GetPackagePurchaseRecommendations_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `count` | int32 | 1 | The number of items |
> | `additional_source_items` | array (object (`StoreItemID`)) | 2 | A list of `StoreItemID` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreRecommendations_GetPackagePurchaseRecommendations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `recommendations` | array (object (`CStoreRecommendations_GetPackagePurchaseRecommendations_Response_Recommendation`)) | 1 | A list of `CStoreRecommendations_GetPackagePurchaseRecommendations_Response_Recommendation` objects |

## Example
`TODO`
