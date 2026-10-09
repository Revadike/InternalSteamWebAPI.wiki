 # GET /contenthub/ajaxgetdlcstatsforuser

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/contenthub/ajaxgetdlcstatsforuser`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `games_owned` | number | The number of games owned |
> | `dlc_owned` | number | The number of DLC owned |
> | `dlc_not_owned` | number | The number of DLC not owned |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetdlcstatsforuser?origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "success": 1,
    "games_owned": 15044,
    "dlc_owned": 2872,
    "dlc_not_owned": 29650
}
```