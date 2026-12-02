# GET /um/Player/GetMutualFriendsForIncomingInvites/

Calls the `Player.GetMutualFriendsForIncomingInvites` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetMutualFriendsForIncomingInvites/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetMutualFriendsForIncomingInvites_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetMutualFriendsForIncomingInvites_Request`
>
> The `CPlayer_GetMutualFriendsForIncomingInvites_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetMutualFriendsForIncomingInvites_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `incoming_invite_mutual_friends_lists` | array (object (`CPlayer_IncomingInviteMutualFriendList`)) | 1 | A list of `CPlayer_IncomingInviteMutualFriendList` objects |

## Example
`TODO`
