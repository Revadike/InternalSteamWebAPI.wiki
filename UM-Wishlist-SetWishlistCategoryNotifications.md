# POST /um/Wishlist/SetWishlistCategoryNotifications/

Calls the `Wishlist.SetWishlistCategoryNotifications` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/SetWishlistCategoryNotifications/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CWishlist_SetWishlistCategoryNotifications_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message.
>
> **Message**: `CWishlist_SetWishlistCategoryNotifications_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categories` | array (object (`CWishlist_SetWishlistCategoryNotifications_Request_CategorySettings`)) | 1 | The category IDs |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_SetWishlistCategoryNotifications_Response`
>
> The `CWishlist_SetWishlistCategoryNotifications_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
