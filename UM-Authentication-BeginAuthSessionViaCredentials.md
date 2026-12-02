# POST /um/Authentication/BeginAuthSessionViaCredentials/

Calls the `Authentication.BeginAuthSessionViaCredentials` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/BeginAuthSessionViaCredentials/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_BeginAuthSessionViaCredentials_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_BeginAuthSessionViaCredentials_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `device_friendly_name` | string | 1 | `TODO` |
> | `account_name` | string | 2 | `TODO` |
> | `encrypted_password` | string | 3 | `TODO` |
> | `encryption_timestamp` | uint64 | 4 | `TODO` |
> | `remember_login` | bool | 5 | `TODO` |
> | `platform_type` | int32 | 6 | An enum value |
> | `persistence` | int32 | 7 | An enum value |
> | `website_id` | string | 8 | `TODO` |
> | `device_details` | object (`CAuthentication_DeviceDetails`) | 9 | A `CAuthentication_DeviceDetails` object |
> | `guard_data` | string | 10 | `TODO` |
> | `language` | uint32 | 11 | The language (e.g. `english`) |
> | `qos_level` | int32 | 12 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAuthentication_BeginAuthSessionViaCredentials_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `request_id` | bytes | 2 | `TODO` |
> | `interval` | float | 3 | `TODO` |
> | `allowed_confirmations` | array (object (`CAuthentication_AllowedConfirmation`)) | 4 | A list of `CAuthentication_AllowedConfirmation` objects |
> | `steamid` | uint64 | 5 | The 64-bit SteamID |
> | `weak_token` | string | 6 | `TODO` |
> | `agreement_session_url` | string | 7 | `TODO` |
> | `extended_error_message` | string | 8 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
