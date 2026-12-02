# POST /um/TwoFactor/QueryStatus/

Calls the `TwoFactor.QueryStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/QueryStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_Status_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_Status_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `include` | int32 | 2 | An enum value |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_Status_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `state` | uint32 | 1 | `TODO` |
> | `inactivation_reason` | uint32 | 2 | `TODO` |
> | `authenticator_type` | uint32 | 3 | `TODO` |
> | `authenticator_allowed` | bool | 4 | `TODO` |
> | `steamguard_scheme` | uint32 | 5 | `TODO` |
> | `token_gid` | string | 6 | `TODO` |
> | `email_validated` | bool | 7 | `TODO` |
> | `device_identifier` | string | 8 | `TODO` |
> | `time_created` | uint32 | 9 | Unix timestamp when the item was created |
> | `revocation_attempts_remaining` | uint32 | 10 | `TODO` |
> | `classified_agent` | string | 11 | `TODO` |
> | `allow_external_authenticator` | bool | 12 | `TODO` |
> | `time_transferred` | uint32 | 13 | `TODO` |
> | `version` | uint32 | 14 | `TODO` |
> | `last_seen_auth_token_id` | fixed64 | 15 | `TODO` |
> | `usages` | array (object (`CTwoFactor_UsageEvent`)) | 16 | A list of `CTwoFactor_UsageEvent` objects |

## Example
`TODO`
