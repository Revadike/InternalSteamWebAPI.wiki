# POST /um/UserAccount/GetAccountLinkStatus/

Calls the `UserAccount.GetAccountLinkStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/GetAccountLinkStatus/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CUserAccount_GetAccountLinkStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message.
>
> **Message**: `CUserAccount_GetAccountLinkStatus_Request`
>
> The `CUserAccount_GetAccountLinkStatus_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CUserAccount_GetAccountLinkStatus_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `pwid` | uint32 | 1 | `TODO` |
> | `identity_verification` | uint32 | 2 | `TODO` |
> | `performed_age_verification` | bool | 3 | `TODO` |

## Example
`TODO`
