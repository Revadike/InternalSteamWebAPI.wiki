# GET /en/about/stats
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `www.valvesoftware.com`
> 
> **Path**: `/en/about/stats`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `users_online` | string | `TODO` |
> | `users_ingame` | string | `TODO` |

## Example
```
GET https://www.valvesoftware.com/en/about/stats
```
```json
{
    "users_online": "22,543,713",
    "users_ingame": "5,877,854"
}
```