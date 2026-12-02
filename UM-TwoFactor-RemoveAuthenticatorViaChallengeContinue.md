# POST /um/TwoFactor/RemoveAuthenticatorViaChallengeContinue/

Calls the `TwoFactor.RemoveAuthenticatorViaChallengeContinue` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/RemoveAuthenticatorViaChallengeContinue/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_RemoveAuthenticatorViaChallengeContinue_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_RemoveAuthenticatorViaChallengeContinue_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sms_code` | string | 1 | `TODO` |
> | `generate_new_token` | bool | 2 | `TODO` |
> | `version` | uint32 | 3 | `TODO` |
> | `caller_version` | uint32 | 4 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_RemoveAuthenticatorViaChallengeContinue_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `success` | bool | 1 | Whether the request was successful |
> | `replacement_token` | object (`CRemoveAuthenticatorViaChallengeContinue_Replacement_Token`) | 2 | A `CRemoveAuthenticatorViaChallengeContinue_Replacement_Token` object |

## Example
`TODO`
