# POST /um/Community/SetRecommendationBotReviewStatus/

Calls the `Community.SetRecommendationBotReviewStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/SetRecommendationBotReviewStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_SetRecommendationBotReviewStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_SetRecommendationBotReviewStatus_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `review_labels` | array (object (`CCommunity_SetRecommendationBotReviewStatus_Request_ReviewLabel`)) | 1 | A list of `CCommunity_SetRecommendationBotReviewStatus_Request_ReviewLabel` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_SetRecommendationBotReviewStatus_Response`
>
> The `CCommunity_SetRecommendationBotReviewStatus_Response` message has no fields.

## Example
`TODO`
