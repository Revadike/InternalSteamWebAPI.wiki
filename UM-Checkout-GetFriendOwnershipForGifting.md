# GET /um/Checkout/GetFriendOwnershipForGifting/

Calls the `Checkout.GetFriendOwnershipForGifting` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Checkout/GetFriendOwnershipForGifting/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCheckout_GetFriendOwnershipForGifting_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_checkout.proto) protobuf message |
>
> **Message**: `CCheckout_GetFriendOwnershipForGifting_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `item_ids` | array (object (`StoreItemID`)) | 1 | A list of `StoreItemID` objects |

## Response
> ### 200 OK
>
> **Message**: `CCheckout_GetFriendOwnershipForGifting_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ownership_info` | array (object (`CCheckout_GetFriendOwnershipForGifting_Response_OwnershipInfo`)) | 1 | A list of `CCheckout_GetFriendOwnershipForGifting_Response_OwnershipInfo` objects |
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
`TODO`
