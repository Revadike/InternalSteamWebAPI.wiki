# GET /api/gettransactionprice

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/gettransactionprice/`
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
> | `ssa_last_updated` | string | `TODO` |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message |

## Example
```
GET https://store.steampowered.com/api/gettransactionprice/?cc=us&l=english&transid=5405998248779196793
```
```json
{
    "success": 2,
    "purchaseresultdetail": 7,
    "ssa_last_updated": "28 Aug, 2020"
}
```