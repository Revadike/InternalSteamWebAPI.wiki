# POST /um/TwoFactor/FinalizeAddAuthenticator/

Calls the `TwoFactor.FinalizeAddAuthenticator` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/FinalizeAddAuthenticator/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_FinalizeAddAuthenticator_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_FinalizeAddAuthenticator_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `authenticator_code` | string | 2 | `TODO` |
> | `authenticator_time` | uint64 | 3 | `TODO` |
> | `activation_code` | string | 4 | `TODO` |
> | `http_headers` | array (string) | 5 | `TODO` |
> | `validate_sms_code` | bool | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_FinalizeAddAuthenticator_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `success` | bool | 1 | Whether the request was successful |
> | `server_time` | uint64 | 3 | `TODO` |
> | `status` | int32 | 4 | The status |
> | `next_step` | int32 | 5 | An enum value |

## Example
`TODO`
