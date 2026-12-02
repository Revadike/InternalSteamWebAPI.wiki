# POST /um/Authentication/GetAuthSessionInfo/

Calls the `Authentication.GetAuthSessionInfo` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/GetAuthSessionInfo/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_GetAuthSessionInfo_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_GetAuthSessionInfo_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_GetAuthSessionInfo_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ip` | string | 1 | `TODO` |
> | `geoloc` | string | 2 | `TODO` |
> | `city` | string | 3 | `TODO` |
> | `state` | string | 4 | `TODO` |
> | `country` | string | 5 | `TODO` |
> | `platform_type` | int32 | 6 | An enum value |
> | `device_friendly_name` | string | 7 | `TODO` |
> | `version` | int32 | 8 | `TODO` |
> | `login_history` | int32 | 9 | An enum value |
> | `requestor_location_mismatch` | bool | 10 | `TODO` |
> | `high_usage_login` | bool | 11 | `TODO` |
> | `requested_persistence` | int32 | 12 | An enum value |
> | `device_trust` | int32 | 13 | `TODO` |
> | `app_type` | int32 | 14 | An enum value |

## Example
`TODO`
