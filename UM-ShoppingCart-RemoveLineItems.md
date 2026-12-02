# POST /um/ShoppingCart/RemoveLineItems/

Calls the `ShoppingCart.RemoveLineItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ShoppingCart/RemoveLineItems/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CShoppingCart_RemoveLineItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_shoppingcart.proto) protobuf message.
>
> **Message**: `CShoppingCart_RemoveLineItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `gidlineitems` | array (uint64) | 2 | `TODO` |
> | `browserid` | uint64 | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CShoppingCart_RemoveLineItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `contents` | object (`CShoppingCart_Contents`) | 1 | A `CShoppingCart_Contents` object |
> | `result_details` | array (uint32) | 2 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
