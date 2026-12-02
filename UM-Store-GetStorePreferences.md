# GET /um/Store/GetStorePreferences/

Calls the `Store.GetStorePreferences` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetStorePreferences/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetStorePreferences_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetStorePreferences_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `country_code` | string | 1 | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetStorePreferences_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `preferences` | object (`CStore_UserPreferences`) | 1 | A `CStore_UserPreferences` object |
> | `tag_preferences` | object (`CStore_UserTagPreferences`) | 2 | A `CStore_UserTagPreferences` object |
> | `content_descriptor_preferences` | object (`UserContentDescriptorPreferences`) | 3 | A `UserContentDescriptorPreferences` object |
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
```http
GET https://store.steampowered.com/um/Store/GetStorePreferences/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "preferences": {
        "primary_language": 0,
        "secondary_languages": "1",
        "platform_windows": true,
        "platform_mac": true,
        "platform_linux": true,
        "timestamp_updated": 1795115580,
        "hide_store_broadcast": true,
        "review_score_preference": 1,
        "timestamp_content_descriptor_preferences_updated": 1536748146,
        "provide_deck_feedback": 2,
        "game_frame_rate_reporting": 2,
        "disable_microtrailers": false,
        "disable_animated_marketing": false
    },
    "tag_preferences": {},
    "content_descriptor_preferences": {}
}
```
