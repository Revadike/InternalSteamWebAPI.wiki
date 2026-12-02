# POST /um/Authentication/BeginAuthSessionViaQR/

Calls the `Authentication.BeginAuthSessionViaQR` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/BeginAuthSessionViaQR/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_BeginAuthSessionViaQR_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_BeginAuthSessionViaQR_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `device_friendly_name` | string | 1 | `TODO` |
> | `platform_type` | int32 | 2 | An enum value |
> | `device_details` | object (`CAuthentication_DeviceDetails`) | 3 | A `CAuthentication_DeviceDetails` object |
> | `website_id` | string | 4 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAuthentication_BeginAuthSessionViaQR_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `challenge_url` | string | 2 | `TODO` |
> | `request_id` | bytes | 3 | `TODO` |
> | `interval` | float | 4 | `TODO` |
> | `allowed_confirmations` | array (object (`CAuthentication_AllowedConfirmation`)) | 5 | A list of `CAuthentication_AllowedConfirmation` objects |
> | `version` | int32 | 6 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
