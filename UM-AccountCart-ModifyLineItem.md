# POST /um/AccountCart/ModifyLineItem/

Calls the `AccountCart.ModifyLineItem` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/ModifyLineItem/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountCart_ModifyLineItem_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message.
>
> **Message**: `CAccountCart_ModifyLineItem_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `line_item_id` | uint64 | 1 | `TODO` |
> | `user_country` | string | 2 | The country code of the region (e.g. `US`) |
> | `gift_info` | object (`CartGiftInfo`) | 10 | A `CartGiftInfo` object |
> | `flags` | object (`AccountCartLineItemFlags`) | 11 | A `AccountCartLineItemFlags` object |
> | `apply_gidcoupon` | uint64 | 12 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_ModifyLineItem_Response`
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
