# GET /um/FriendsList/GetCategories/

Calls the `FriendsList.GetCategories` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FriendsList/GetCategories/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFriendsList_GetCategories_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_friendslist.proto) protobuf message |
>
> **Message**: `CFriendsList_GetCategories_Request`
>
> The `CFriendsList_GetCategories_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CFriendsList_GetCategories_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categories` | array (object (`CFriendsListCategory`)) | 1 | The category IDs |

## Example
`TODO`
