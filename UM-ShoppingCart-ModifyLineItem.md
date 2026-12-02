# POST /um/ShoppingCart/ModifyLineItem/

Calls the `ShoppingCart.ModifyLineItem` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ShoppingCart/ModifyLineItem/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CShoppingCart_ModifyLineItem_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_shoppingcart.proto) protobuf message.
>
> **Message**: `CShoppingCart_ModifyLineItem_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `gidlineitem` | uint64 | 2 | `TODO` |
> | `gift_info` | object (`CartGiftInfo`) | 3 | A `CartGiftInfo` object |

## Response
> ### 200 OK
>
> **Message**: `CShoppingCart_ModifyLineItem_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `contents` | object (`CShoppingCart_Contents`) | 1 | A `CShoppingCart_Contents` object |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
