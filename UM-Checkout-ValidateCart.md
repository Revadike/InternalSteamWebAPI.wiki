# GET /um/Checkout/ValidateCart/

Calls the `Checkout.ValidateCart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Checkout/ValidateCart/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCheckout_ValidateCart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_checkout.proto) protobuf message |
>
> **Message**: `CCheckout_ValidateCart_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |
> | `gift_info` | object (`CartGiftInfo`) | 4 | A `CartGiftInfo` object |
> | `gidreplayoftransid` | fixed64 | 5 | `TODO` |
> | `for_init_purchase` | bool | 6 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CCheckout_ValidateCart_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cart_items` | array (object (`CCheckout_ValidateCart_Response_CartItem`)) | 1 | A list of `CCheckout_ValidateCart_Response_CartItem` objects |
> | `estimated_totals` | object (`CCheckout_ValidateCart_Response_EstimatedTotals`) | 5 | A `CCheckout_ValidateCart_Response_EstimatedTotals` object |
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
