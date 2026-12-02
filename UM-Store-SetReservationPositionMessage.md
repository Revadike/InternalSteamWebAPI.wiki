# POST /um/Store/SetReservationPositionMessage/

Calls the `Store.SetReservationPositionMessage` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/SetReservationPositionMessage/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_SetReservationPositionMessage_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_SetReservationPositionMessage_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `settings` | array (object (`CReservationPositionMessage`)) | 1 | A list of `CReservationPositionMessage` objects |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_SetReservationPositionMessage_Response`
>
> The `CStore_SetReservationPositionMessage_Response` message has no fields.

## Example
`TODO`
