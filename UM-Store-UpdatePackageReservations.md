# POST /um/Store/UpdatePackageReservations/

Calls the `Store.UpdatePackageReservations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/UpdatePackageReservations/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_UpdatePackageReservations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_UpdatePackageReservations_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `packages_to_reserve` | array (uint32) | 1 | `TODO` |
> | `packages_to_unreserve` | array (uint32) | 2 | `TODO` |
> | `country_code` | string | 3 | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
>
> **Message**: `CStore_UpdatePackageReservations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `reservation_status` | array (object (`CPackageReservationStatus`)) | 1 | A list of `CPackageReservationStatus` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
