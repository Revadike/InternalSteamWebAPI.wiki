# POST /um/Authentication/NotifyRiskQuizResults/

Calls the `Authentication.NotifyRiskQuizResults` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Authentication/NotifyRiskQuizResults/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAuthentication_NotifyRiskQuizResults_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_authentication.proto) protobuf message.
>
> **Message**: `CAuthentication_NotifyRiskQuizResults_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_id` | uint64 | 1 | `TODO` |
> | `results` | object (`CAuthentication_NotifyRiskQuizResults_Notification_RiskQuizResults`) | 2 | The results |
> | `selected_action` | string | 3 | `TODO` |
> | `did_confirm_login` | bool | 4 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `NoResponse`
>
> The `NoResponse` message has no fields.

## Example
`TODO`
