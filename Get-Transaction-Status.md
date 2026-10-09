# GET /api/gettransactionstatus

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/gettransactionstatus/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `transid` | string | Yes | The transaction ID |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `purchaseresultdetail` | number | The purchase result detail code |
> | `total` | object | The total |
> | `total.currency` | string | The currency code |
> | `total.final` | number | The post-discount price |
> | `total.initial` | number | The pre-discount price |
> | `payment_method` | number | The payment method |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message |

## Example
```
GET https://store.steampowered.com/api/gettransactionstatus/?cc=us&l=english&transid=5405998248774774145
```
```json
{
    "success": 1,
    "purchaseresultdetail": 0,
    "total": {
        "currency": "EUR",
        "final": 99,
        "initial": 99
    },
    "payment_method": 128
}
```