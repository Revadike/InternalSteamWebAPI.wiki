# GET /um/Player/GetTimeSSAAccepted/

Calls the `Player.GetTimeSSAAccepted` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetTimeSSAAccepted/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetTimeSSAAccepted_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetTimeSSAAccepted_Request`
>
> The `CPlayer_GetTimeSSAAccepted_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetTimeSSAAccepted_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `time_ssa_accepted` | uint32 | 1 | `TODO` |
> | `time_ssa_updated` | uint32 | 2 | `TODO` |
> | `time_chinassa_accepted` | uint32 | 3 | `TODO` |

## Example
`TODO`
