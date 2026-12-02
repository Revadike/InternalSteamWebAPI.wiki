# POST /um/Authentication/GetAuthSessionRiskInfo/

Calls the `Authentication.GetAuthSessionRiskInfo` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/GetAuthSessionRiskInfo/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_GetAuthSessionRiskInfo_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_GetAuthSessionRiskInfo_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `language` | uint32 | 2 | The language (e.g. `english`) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CAuthentication_GetAuthSessionRiskInfo_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `location_confirmer` | string | 1 | `TODO` |
> | `location_requestor` | string | 2 | `TODO` |
> | `location_other` | string | 3 | `TODO` |
> | `platform_type` | int32 | 4 | An enum value |

## Example
`TODO`
