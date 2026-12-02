# POST /um/UserAccount/CreateFriendInviteToken/

Calls the `UserAccount.CreateFriendInviteToken` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/CreateFriendInviteToken/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CUserAccount_CreateFriendInviteToken_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message.
>
> **Message**: `CUserAccount_CreateFriendInviteToken_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invite_limit` | uint32 | 1 | `TODO` |
> | `invite_duration` | uint32 | 2 | `TODO` |
> | `invite_note` | string | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CUserAccount_CreateFriendInviteToken_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invite_token` | string | 1 | `TODO` |
> | `invite_limit` | uint64 | 2 | `TODO` |
> | `invite_duration` | uint64 | 3 | `TODO` |
> | `time_created` | fixed32 | 4 | Unix timestamp when the item was created |
> | `valid` | bool | 5 | `TODO` |

## Example
`TODO`
