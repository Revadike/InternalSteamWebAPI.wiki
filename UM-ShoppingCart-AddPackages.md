# POST /um/ShoppingCart/AddPackages/

Calls the `ShoppingCart.AddPackages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ShoppingCart/AddPackages/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CShoppingCart_AddPackages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_shoppingcart.proto) protobuf message.
>
> **Message**: `CShoppingCart_AddPackages_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `browserid` | uint64 | 2 | `TODO` |
> | `cart_items` | array (object (`CShoppingCart_PackageItem`)) | 4 | A list of `CShoppingCart_PackageItem` objects |
> | `store_country_code` | string | 5 | `TODO` |
> | `beta_mode` | bool | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CShoppingCart_AddPackages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `contents` | object (`CShoppingCart_Contents`) | 2 | A `CShoppingCart_Contents` object |
> | `result_details` | array (uint32) | 3 | `TODO` |

## Example
`TODO`
