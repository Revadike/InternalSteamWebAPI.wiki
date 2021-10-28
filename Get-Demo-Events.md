# GET /saleaction/ajaxgetdemoevents
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/saleaction/ajaxgetdemoevents`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appids[]` | string | `TODO` | `TODO` |
> | `cc` | string | `TODO` | `TODO` |
> | `origin` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `info[]` | array | `TODO` |
> | `info[].appid` | number | `TODO` |
> | `info[].demo_appid` | number | `TODO` |
> | `info[].demo_package_id` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetdemoevents?appids[]=107100&cc=NL&origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "success": 1,
    "info": [
        {
            "appid": 107100,
            "demo_appid": 107110,
            "demo_package_id": 0
        }
    ]
}
```