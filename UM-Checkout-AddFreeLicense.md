# POST /um/Checkout/AddFreeLicense/

Calls the `Checkout.AddFreeLicense` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Checkout/AddFreeLicense/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCheckout_AddFreeLicense_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_checkout.proto) protobuf message.
>
> **Message**: `CCheckout_AddFreeLicense_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `item_id` | object (`StoreItemID`) | 1 | A `StoreItemID` object |

## Response
> ### 200 OK
>
> **Message**: `CCheckout_AddFreeLicense_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `packageids_added` | array (uint32) | 1 | `TODO` |
> | `appids_added` | array (uint32) | 2 | `TODO` |
> | `purchase_result_detail` | uint32 | 3 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
