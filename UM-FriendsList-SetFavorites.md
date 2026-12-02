# POST /um/FriendsList/SetFavorites/

Calls the `FriendsList.SetFavorites` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FriendsList/SetFavorites/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFriendsList_SetFavorites_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_friendslist.proto) protobuf message.
>
> **Message**: `CFriendsList_SetFavorites_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `favorites` | array (object (`CFriendsListFavoriteEntry`)) | 1 | A list of `CFriendsListFavoriteEntry` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CFriendsList_SetFavorites_Response`
>
> The `CFriendsList_SetFavorites_Response` message has no fields.

## Example
`TODO`
