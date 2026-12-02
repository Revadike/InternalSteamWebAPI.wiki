# GET /um/Wishlist/GetWishlistItemCount/

Calls the `Wishlist.GetWishlistItemCount` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Wishlist/GetWishlistItemCount/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CWishlist_GetWishlistItemCount_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_wishlist.proto) protobuf message |
>
> **Message**: `CWishlist_GetWishlistItemCount_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CWishlist_GetWishlistItemCount_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `count` | uint32 | 1 | The number of items |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/Wishlist/GetWishlistItemCount/?input_protobuf_encoded=CRLl7QQBABAB
```
```json
{
    "steamid": "76561198042965266"
}
```
`X-eresult: 1`
```json
{
    "count": 1379
}
```
