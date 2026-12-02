# GET /um/AccountPrivacy/GetCookiePreferences/

Calls the `AccountPrivacy.GetCookiePreferences` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountPrivacy/GetCookiePreferences/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAccountPrivacy_GetCookiePreferences_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountprivacy.proto) protobuf message |
>
> **Message**: `CAccountPrivacy_GetCookiePreferences_Request`
>
> The `CAccountPrivacy_GetCookiePreferences_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CAccountPrivacy_GetCookiePreferences_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `preferences` | object (`CAccountPrivacyCookiePreferences`) | 1 | A `CAccountPrivacyCookiePreferences` object |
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
GET https://store.steampowered.com/um/AccountPrivacy/GetCookiePreferences/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "preferences": {
        "version": 1,
        "preference_state": 2,
        "utm_enabled": false
    }
}
```
