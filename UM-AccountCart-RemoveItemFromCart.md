# POST /um/AccountCart/RemoveItemFromCart/

Calls the `AccountCart.RemoveItemFromCart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/RemoveItemFromCart/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountCart_RemoveItemFromCart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message.
>
> **Message**: `CAccountCart_RemoveItemFromCart_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `line_item_id` | uint64 | 1 | `TODO` |
> | `user_country` | string | 2 | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_RemoveItemFromCart_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cart` | object (`AccountCartContents`) | 1 | The cart |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
