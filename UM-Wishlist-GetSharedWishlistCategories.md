# GET /um/Wishlist/GetSharedWishlistCategories/

Calls the `Wishlist.GetSharedWishlistCategories` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetSharedWishlistCategories/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetSharedWishlistCategories_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetSharedWishlistCategories_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `share_token` | string | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetSharedWishlistCategories_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categories` | array (object (`CWishlistCategory`)) | 1 | The category IDs |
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
