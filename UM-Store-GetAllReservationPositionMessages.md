# GET /um/Store/GetAllReservationPositionMessages/

Calls the `Store.GetAllReservationPositionMessages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetAllReservationPositionMessages/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetAllReservationPositionMessages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetAllReservationPositionMessages_Request`
>
> The `CStore_GetAllReservationPositionMessages_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_GetAllReservationPositionMessages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `settings` | array (object (`CReservationPositionMessage`)) | 1 | A list of `CReservationPositionMessage` objects |

## Example
`TODO`
