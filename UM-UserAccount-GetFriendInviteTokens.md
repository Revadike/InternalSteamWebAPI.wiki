# POST /um/UserAccount/GetFriendInviteTokens/

Calls the `UserAccount.GetFriendInviteTokens` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/GetFriendInviteTokens/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CUserAccount_GetFriendInviteTokens_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message.
>
> **Message**: `CUserAccount_GetFriendInviteTokens_Request`
>
> The `CUserAccount_GetFriendInviteTokens_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CUserAccount_GetFriendInviteTokens_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `tokens` | array (object (`CUserAccount_CreateFriendInviteToken_Response`)) | 1 | A list of `CUserAccount_CreateFriendInviteToken_Response` objects |

## Example
`TODO`
