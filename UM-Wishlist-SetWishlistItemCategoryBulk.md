# POST /um/Wishlist/SetWishlistItemCategoryBulk/

Calls the `Wishlist.SetWishlistItemCategoryBulk` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/SetWishlistItemCategoryBulk/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CWishlist_SetWishlistItemCategoryBulk_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message.
>
> **Message**: `CWishlist_SetWishlistItemCategoryBulk_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | array (uint32) | 1 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `categoryid` | uint64 | 2 | `TODO` |
> | `category_name` | string | 3 | `TODO` |
> | `remove` | bool | 4 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_SetWishlistItemCategoryBulk_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `category` | object (`CWishlistCategory`) | 1 | A `CWishlistCategory` object |
> | `appids_updated` | array (uint32) | 2 | `TODO` |
> | `appids_failed` | array (uint32) | 3 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
