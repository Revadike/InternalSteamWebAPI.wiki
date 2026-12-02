# GET /um/Store/GetRecommendedTagsForUser/

Calls the `Store.GetRecommendedTagsForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetRecommendedTagsForUser/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetRecommendedTagsForUser_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetRecommendedTagsForUser_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | string | 2 | The language (e.g. `english`) |
> | `country_code` | string | 3 | The country code of the region (e.g. `US`) |
> | `favor_rarer_tags` | bool | 4 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetRecommendedTagsForUser_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `tags` | array (object (`CStore_GetRecommendedTagsForUser_Response_Tag`)) | 1 | The tags |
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
