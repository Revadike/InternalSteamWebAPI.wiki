# GET /um/Wishlist/GetWishlistItemsOnSale/

Calls the `Wishlist.GetWishlistItemsOnSale` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetWishlistItemsOnSale/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetWishlistItemsOnSale_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetWishlistItemsOnSale_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 2 | The data to include in the response |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetWishlistItemsOnSale_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `items` | array (object (`CWishlist_GetWishlistItemsOnSale_Response_WishlistItem`)) | 1 | A list of `CWishlist_GetWishlistItemsOnSale_Response_WishlistItem` objects |
> | `total_items_on_sale` | int32 | 2 | `TODO` |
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
