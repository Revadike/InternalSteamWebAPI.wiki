# GET /api/createagegatecookie

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/createagegatecookie`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `month` | string | No | `TODO` |
> | `day` | string | No | `TODO` |
> | `year` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `cookie` | string | The cookie |

## Example
```
GET https://store.steampowered.com/api/createagegatecookie?month=1&day=1&year=1970
```
```json
{
    "success": true,
    "cookie": "a0b1c2d3e4f5g6h7i8j9klmn"
}
```