VM157:68 # GET /events/ajaxgeteventdetails
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgeteventdetails`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `uniqueid_list` | string | `TODO` | `TODO` |
> | `clanid_list` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `events[]` | array | `TODO` |

## Example
```
GET https://store.steampowered.com/events/ajaxgeteventdetails?uniqueid_list=1&clanid_list=4777282
```
```json
{
    "success": 1,
    "events": []
}
```