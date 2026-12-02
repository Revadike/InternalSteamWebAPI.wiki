# GET /um/AccountCart/GetCart/

Calls the `AccountCart.GetCart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/GetCart/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CAccountCart_GetCart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message |
>
> **Message**: `CAccountCart_GetCart_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `user_country` | string | 1 | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_GetCart_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `cart` | object (`AccountCartContents`) | 1 | The cart |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/AccountCart/GetCart/?input_protobuf_encoded=CgJOTA%3D%3D
```
```json
{
    "user_country": "NL"
}
```
`X-eresult: 1`
```json
{
    "cart": {
        "line_items": [
            {
                "line_item_id": "5278647966",
                "type": 1,
                "packageid": 540237,
                "is_valid": true,
                "time_added": 1795183597,
                "price_when_added": {
                    "amount_in_cents": "99",
                    "currency_code": 3,
                    "formatted_amount": "0,99€"
                },
                "flags": {
                    "is_gift": false,
                    "is_private": false
                }
            }
        ],
        "subtotal": {
            "amount_in_cents": "99",
            "currency_code": 3,
            "formatted_amount": "0,99€"
        },
        "is_valid": true
    }
}
```
