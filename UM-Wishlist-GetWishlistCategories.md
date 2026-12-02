# GET /um/Wishlist/GetWishlistCategories/

Calls the `Wishlist.GetWishlistCategories` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetWishlistCategories/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetWishlistCategories_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetWishlistCategories_Request`
>
> The `CWishlist_GetWishlistCategories_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetWishlistCategories_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categories` | array (object (`CWishlistCategory`)) | 1 | The category IDs |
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
