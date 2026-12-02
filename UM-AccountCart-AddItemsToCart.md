# POST /um/AccountCart/AddItemsToCart/

Calls the `AccountCart.AddItemsToCart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/AddItemsToCart/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountCart_AddItemsToCart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message.
>
> **Message**: `CAccountCart_AddItemsToCart_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `user_country` | string | 1 | The country code of the region (e.g. `US`) |
> | `items` | array (object (`CAccountCart_AddItemsToCart_Request_ItemToAdd`)) | 2 | A list of `CAccountCart_AddItemsToCart_Request_ItemToAdd` objects |
> | `navdata` | object (`CUserInterface_NavData`) | 3 | A `CUserInterface_NavData` object |

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_AddItemsToCart_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `line_item_ids` | array (uint64) | 1 | `TODO` |
> | `cart` | object (`AccountCartContents`) | 2 | The cart |
> | `replaced_packages` | array (uint32) | 3 | `TODO` |
> | `existing_billing_agreementid` | uint64 | 4 | `TODO` |
> | `new_billing_agreement_recurring_packageid` | uint32 | 5 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
