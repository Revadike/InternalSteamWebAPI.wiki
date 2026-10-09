# GET /api/parseagegatecookie

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/parseagegatecookie/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cookie` | string | No | The cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `month` | number | `TODO` |
> | `day` | string | `TODO` |
> | `year` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/api/parseagegatecookie/?cookie=1-January-2021
```
```json
{
    "success": true,
    "month": 1,
    "day": "1",
    "year": "2021"
}
```