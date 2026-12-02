# POST /um/TwoFactor/RemoveAuthenticatorViaChallengeStart/

Calls the `TwoFactor.RemoveAuthenticatorViaChallengeStart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/RemoveAuthenticatorViaChallengeStart/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_RemoveAuthenticatorViaChallengeStart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_RemoveAuthenticatorViaChallengeStart_Request`
>
> The `CTwoFactor_RemoveAuthenticatorViaChallengeStart_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CTwoFactor_RemoveAuthenticatorViaChallengeStart_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `success` | bool | 1 | Whether the request was successful |

## Example
`TODO`
