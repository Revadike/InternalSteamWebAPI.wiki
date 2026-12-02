# GET /um/StoreQuery/GetItemsByUserRecommendedTags/

Calls the `StoreQuery.GetItemsByUserRecommendedTags` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreQuery/GetItemsByUserRecommendedTags/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreQuery_GetItemsByUserRecommendedTags_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storequery.proto) protobuf message |
>
> **Message**: `CStoreQuery_GetItemsByUserRecommendedTags_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `filters` | object (`CStorePageFilter`) | 2 | The filters |
> | `context` | object (`StoreBrowseContext`) | 5 | The store context |
> | `sections` | array (object (`CStoreQuery_GetItemsByUserRecommendedTags_Request_Section`)) | 6 | A list of `CStoreQuery_GetItemsByUserRecommendedTags_Request_Section` objects |
> | `recommended_tags` | array (object (`CStoreQuery_GetItemsByUserRecommendedTags_Request_RecommendedTag`)) | 7 | A list of `CStoreQuery_GetItemsByUserRecommendedTags_Request_RecommendedTag` objects |

## Response
> ### 200 OK
>
> **Message**: `CStoreQuery_GetItemsByUserRecommendedTags_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sections` | array (object (`CStoreQuery_GetItemsByUserRecommendedTags_Response_Section`)) | 1 | A list of `CStoreQuery_GetItemsByUserRecommendedTags_Response_Section` objects |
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
