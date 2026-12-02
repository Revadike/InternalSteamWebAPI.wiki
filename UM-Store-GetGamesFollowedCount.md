# GET /um/Store/GetGamesFollowedCount/

Calls the `Store.GetGamesFollowedCount` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetGamesFollowedCount/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetGamesFollowedCount_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetGamesFollowedCount_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetGamesFollowedCount_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `followed_game_count` | uint32 | 1 | `TODO` |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
