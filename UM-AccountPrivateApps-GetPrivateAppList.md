# GET /um/AccountPrivateApps/GetPrivateAppList/

Calls the `AccountPrivateApps.GetPrivateAppList` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountPrivateApps/GetPrivateAppList/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAccountPrivateApps_GetPrivateAppList_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountprivateapps.proto) protobuf message |
>
> **Message**: `CAccountPrivateApps_GetPrivateAppList_Request`
>
> The `CAccountPrivateApps_GetPrivateAppList_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CAccountPrivateApps_GetPrivateAppList_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `private_apps` | object (`CAccountPrivateAppList`) | 1 | A `CAccountPrivateAppList` object |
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
GET https://store.steampowered.com/um/AccountPrivateApps/GetPrivateAppList/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "private_apps": {
        "appids": [
            1990740
        ]
    }
}
```
