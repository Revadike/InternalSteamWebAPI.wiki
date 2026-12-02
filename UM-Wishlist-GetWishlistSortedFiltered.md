# GET /um/Wishlist/GetWishlistSortedFiltered/

Calls the `Wishlist.GetWishlistSortedFiltered` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetWishlistSortedFiltered/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetWishlistSortedFiltered_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetWishlistSortedFiltered_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |
> | `sort_order` | int32 | 4 | An enum value |
> | `filters` | object (`CWishlistFilters`) | 5 | The filters |
> | `start_index` | int32 | 6 | `TODO` |
> | `page_size` | int32 | 7 | `TODO` |
> | `share_token` | string | 8 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetWishlistSortedFiltered_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `items` | array (object (`CWishlist_GetWishlistSortedFiltered_Response_WishlistItem`)) | 1 | A list of `CWishlist_GetWishlistSortedFiltered_Response_WishlistItem` objects |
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
