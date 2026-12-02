# POST /um/Wishlist/AddWishlistItemCategory/

Calls the `Wishlist.AddWishlistItemCategory` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/AddWishlistItemCategory/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CWishlist_AddWishlistItemCategory_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message.
>
> **Message**: `CWishlist_AddWishlistItemCategory_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `categoryid` | uint64 | 2 | `TODO` |
> | `category_name` | string | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_AddWishlistItemCategory_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `categoryid` | uint64 | 1 | `TODO` |
> | `name` | string | 2 | The name |
> | `item_count` | int32 | 3 | `TODO` |
> | `notification_opt_in` | bool | 4 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
