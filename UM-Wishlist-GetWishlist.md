# GET /um/Wishlist/GetWishlist/

Calls the `Wishlist.GetWishlist` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetWishlist/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetWishlist_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetWishlist_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetWishlist_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `items` | array (object (`CWishlist_GetWishlist_Response_WishlistItem`)) | 1 | A list of `CWishlist_GetWishlist_Response_WishlistItem` objects |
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
