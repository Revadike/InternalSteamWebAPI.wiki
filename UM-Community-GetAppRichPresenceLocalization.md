# GET /um/Community/GetAppRichPresenceLocalization/

Calls the `Community.GetAppRichPresenceLocalization` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetAppRichPresenceLocalization/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCommunity_GetAppRichPresenceLocalization_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message |
>
> **Message**: `CCommunity_GetAppRichPresenceLocalization_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | int32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `language` | string | 2 | The language (e.g. `english`) |

## Response
> ### 200 OK
>
> **Message**: `CCommunity_GetAppRichPresenceLocalization_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | int32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `token_lists` | array (object (`CCommunity_GetAppRichPresenceLocalization_Response_TokenList`)) | 2 | A list of `CCommunity_GetAppRichPresenceLocalization_Response_TokenList` objects |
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
GET https://store.steampowered.com/um/Community/GetAppRichPresenceLocalization/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "appid": 0
}
```
