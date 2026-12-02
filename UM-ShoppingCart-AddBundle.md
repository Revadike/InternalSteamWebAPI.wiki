# POST /um/ShoppingCart/AddBundle/

Calls the `ShoppingCart.AddBundle` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ShoppingCart/AddBundle/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CShoppingCart_AddBundle_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_shoppingcart.proto) protobuf message.
>
> **Message**: `CShoppingCart_AddBundle_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gidshoppingcart` | uint64 | 1 | `TODO` |
> | `bundleid` | uint32 | 2 | The bundle ID |
> | `browserid` | uint64 | 3 | `TODO` |
> | `store_country` | string | 5 | `TODO` |
> | `quantity` | uint32 | 6 | `TODO` |
> | `beta_mode` | bool | 7 | `TODO` |
> | `gift_info` | object (`CartGiftInfo`) | 8 | A `CartGiftInfo` object |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CShoppingCart_AddBundle_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `contents` | object (`CShoppingCart_Contents`) | 1 | A `CShoppingCart_Contents` object |
> | `result_details` | array (uint32) | 2 | `TODO` |

## Example
`TODO`
