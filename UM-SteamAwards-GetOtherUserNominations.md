# GET /um/SteamAwards/GetOtherUserNominations/

Calls the `SteamAwards.GetOtherUserNominations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/SteamAwards/GetOtherUserNominations/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CSteamAwards_GetOtherUserNominations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_steamawards.proto) protobuf message |
>
> **Message**: `CSteamAwards_GetOtherUserNominations_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `code` | fixed64 | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CSteamAwards_GetUserNominations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `nominations` | array (object (`CSteamAwardsNomination`)) | 1 | A list of `CSteamAwardsNomination` objects |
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
