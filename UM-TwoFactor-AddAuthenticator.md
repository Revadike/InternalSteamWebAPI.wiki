# POST /um/TwoFactor/AddAuthenticator/

Calls the `TwoFactor.AddAuthenticator` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/AddAuthenticator/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_AddAuthenticator_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_AddAuthenticator_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `authenticator_time` | uint64 | 2 | `TODO` |
> | `serial_number` | fixed64 | 3 | `TODO` |
> | `authenticator_type` | uint32 | 4 | `TODO` |
> | `device_identifier` | string | 5 | `TODO` |
> | `http_headers` | array (string) | 7 | `TODO` |
> | `version` | uint32 | 8 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_AddAuthenticator_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `shared_secret` | bytes | 1 | `TODO` |
> | `serial_number` | fixed64 | 2 | `TODO` |
> | `revocation_code` | string | 3 | `TODO` |
> | `uri` | string | 4 | `TODO` |
> | `server_time` | uint64 | 5 | `TODO` |
> | `account_name` | string | 6 | `TODO` |
> | `token_gid` | string | 7 | `TODO` |
> | `identity_secret` | bytes | 8 | `TODO` |
> | `secret_1` | bytes | 9 | `TODO` |
> | `status` | int32 | 10 | The status |
> | `phone_number_hint` | string | 11 | `TODO` |
> | `confirm_type` | int32 | 12 | `TODO` |
> | `next_step` | int32 | 13 | An enum value |

## Example
`TODO`
