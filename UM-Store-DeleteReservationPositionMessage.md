# POST /um/Store/DeleteReservationPositionMessage/

Calls the `Store.DeleteReservationPositionMessage` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/DeleteReservationPositionMessage/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_DeleteReservationPositionMessage_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_DeleteReservationPositionMessage_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `edistributor` | uint32 | 1 | `TODO` |
> | `product_identifier` | string | 2 | `TODO` |
> | `start_queue_position` | uint32 | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_DeleteReservationPositionMessage_Response`
>
> The `CStore_DeleteReservationPositionMessage_Response` message has no fields.

## Example
`TODO`
