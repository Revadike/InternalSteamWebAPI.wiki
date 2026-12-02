# GET /um/StoreRecommendations/GetPackagePurchaseRecommendationsForItems/

Calls the `StoreRecommendations.GetPackagePurchaseRecommendationsForItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreRecommendations/GetPackagePurchaseRecommendationsForItems/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreRecommendations_GetPackagePurchaseRecommendationsForItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storerecommendations.proto) protobuf message |
>
> **Message**: `CStoreRecommendations_GetPackagePurchaseRecommendationsForItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `count` | int32 | 1 | The number of items |
> | `item_ids` | array (object (`StoreItemID`)) | 2 | A list of `StoreItemID` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreRecommendations_GetPackagePurchaseRecommendationsForItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `recommendations` | array (object (`CStoreRecommendations_GetPackagePurchaseRecommendationsForItems_Response_Recommendation`)) | 1 | A list of `CStoreRecommendations_GetPackagePurchaseRecommendationsForItems_Response_Recommendation` objects |

## Example
`TODO`
