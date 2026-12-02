# POST /um/Authentication/PollAuthSessionStatus/

Calls the `Authentication.PollAuthSessionStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/PollAuthSessionStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_PollAuthSessionStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_PollAuthSessionStatus_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `request_id` | bytes | 2 | `TODO` |
> | `token_to_revoke` | fixed64 | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAuthentication_PollAuthSessionStatus_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `new_client_id` | uint64 | 1 | `TODO` |
> | `new_challenge_url` | string | 2 | `TODO` |
> | `refresh_token` | string | 3 | `TODO` |
> | `access_token` | string | 4 | `TODO` |
> | `had_remote_interaction` | bool | 5 | `TODO` |
> | `account_name` | string | 6 | `TODO` |
> | `new_guard_data` | string | 7 | `TODO` |
> | `agreement_session_url` | string | 8 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
