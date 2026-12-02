# POST /um/TwoFactor/RemoveAuthenticator/

Calls the `TwoFactor.RemoveAuthenticator` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/RemoveAuthenticator/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_RemoveAuthenticator_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_RemoveAuthenticator_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `revocation_code` | string | 2 | `TODO` |
> | `revocation_reason` | uint32 | 5 | `TODO` |
> | `steamguard_scheme` | uint32 | 6 | `TODO` |
> | `remove_all_steamguard_cookies` | bool | 7 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_RemoveAuthenticator_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `success` | bool | 1 | Whether the request was successful |
> | `server_time` | uint64 | 3 | `TODO` |
> | `revocation_attempts_remaining` | uint32 | 5 | `TODO` |

## Example
`TODO`
