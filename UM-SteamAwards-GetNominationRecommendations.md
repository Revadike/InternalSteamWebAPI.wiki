# GET /um/SteamAwards/GetNominationRecommendations/

Calls the `SteamAwards.GetNominationRecommendations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/SteamAwards/GetNominationRecommendations/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CSteamAwards_GetNominationRecommendations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_steamawards.proto) protobuf message |
>
> **Message**: `CSteamAwards_GetNominationRecommendations_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `category_id` | uint32 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CSteamAwards_GetNominationRecommendations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `played_app` | array (object (`CSteamAwards_GetNominationRecommendations_Response_PlayedApps`)) | 1 | A list of `CSteamAwards_GetNominationRecommendations_Response_PlayedApps` objects |
> | `suggested_events` | array (object (`CSteamAwards_GetNominationRecommendations_Response_SuggestedEvent`)) | 2 | A list of `CSteamAwards_GetNominationRecommendations_Response_SuggestedEvent` objects |
> | `suggested_apps` | array (object (`CSteamAwards_GetNominationRecommendations_Response_SuggestedApp`)) | 3 | A list of `CSteamAwards_GetNominationRecommendations_Response_SuggestedApp` objects |
> | `debug_query` | string | 4 | `TODO` |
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
