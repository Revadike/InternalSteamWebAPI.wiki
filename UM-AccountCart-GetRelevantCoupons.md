# POST /um/AccountCart/GetRelevantCoupons/

Calls the `AccountCart.GetRelevantCoupons` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/GetRelevantCoupons/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountCart_GetRelevantCoupons_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message.
>
> **Message**: `CAccountCart_GetRelevantCoupons_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | uint32 | 1 | The language (e.g. `english`) |

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_GetRelevantCoupons_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `line_items` | array (object (`CAccountCart_GetRelevantCoupons_Response_LineItemCoupons`)) | 1 | The line items in the cart |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
