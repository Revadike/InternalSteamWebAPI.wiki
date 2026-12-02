# GET /um/ShoppingCart/GetShoppingCartContents/

Calls the `ShoppingCart.GetShoppingCartContents` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ShoppingCart/GetShoppingCartContents/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CShoppingCart_GetContents_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_shoppingcart.proto) protobuf message |
>
> **Message**: `CShoppingCart_GetContents_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CShoppingCart_GetContents_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `contents` | object (`CShoppingCart_Contents`) | 2 | A `CShoppingCart_Contents` object |
> | `time_created` | uint32 | 3 | Unix timestamp when the item was created |
> | `merged_into_account_cart` | bool | 4 | `TODO` |
> | `steamid_requester` | fixed64 | 5 | `TODO` |
> | `purchase_request_id` | uint64 | 6 | `TODO` |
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
