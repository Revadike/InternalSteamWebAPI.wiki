# GET /api/getcart

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/getcart/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `cart` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `cart` | object | `TODO` |
> | `cart.gid` | string | The 64-bit ID of the cart |
> | `cart.packages[]` | array | The packages |
> | `cart.packages[].lineitemid` | string | `TODO` |
> | `cart.packages[].packageid` | number | The Steam package ID |
> | `cart.packages[].name` | string | The name |
> | `cart.packages[].price` | object | The price |
> | `cart.packages[].price.currency` | string | The currency code |
> | `cart.packages[].price.initial` | number | The pre-discount price |
> | `cart.packages[].price.final` | number | The post-discount price |
> | `cart.packages[].price.discount_percent` | number | The discount percentage |
> | `cart.enable_self_purchase` | boolean | `TODO` |
> | `cart.enable_gift_purchase` | boolean | `TODO` |
> | `success` | boolean | Whether the request was successful |

## Example
```
GET https://store.steampowered.com/api/getcart/?cc=us&l=english&cart=4696681304038407827
```
```json
{
    "cart": {
        "gid": "4696681304038407827",
        "packages": [
            {
                "lineitemid": "4696681304051514286",
                "packageid": 38846,
                "name": "Superpower 2",
                "price": {
                    "currency": "EUR",
                    "initial": 999,
                    "final": 99,
                    "discount_percent": 90
                }
            }
        ],
        "enable_self_purchase": true,
        "enable_gift_purchase": true
    },
    "success": true
}
```