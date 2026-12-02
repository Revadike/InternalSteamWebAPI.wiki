# GET /um/SteamAwards/GetUserNominations/

Calls the `SteamAwards.GetUserNominations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/SteamAwards/GetUserNominations/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CSteamAwards_GetUserNominations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_steamawards.proto) protobuf message |
>
> **Message**: `CSteamAwards_GetUserNominations_Request`
>
> The `CSteamAwards_GetUserNominations_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CSteamAwards_GetUserNominations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `nominations` | array (object (`CSteamAwardsNomination`)) | 1 | A list of `CSteamAwardsNomination` objects |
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
GET https://store.steampowered.com/um/SteamAwards/GetUserNominations/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "nominations": [
        {
            "category_id": 150,
            "appid": 1174180,
            "last_updated": 1795457767
        },
        {
            "category_id": 151,
            "appid": 3764200,
            "last_updated": 1795457820
        },
        {
            "category_id": 152,
            "appid": 4884540,
            "last_updated": 1795457853
        },
        "..."
    ]
}
```
