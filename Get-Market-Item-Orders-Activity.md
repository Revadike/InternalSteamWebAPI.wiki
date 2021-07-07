# GET /market/itemordersactivity

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/itemordersactivity`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `country` | string | `TODO` | `TODO` |
> | `language` | string | `TODO` | `TODO` |
> | `currency` | string | `TODO` | `TODO` |
> | `item_nameid` | string | `TODO` | `TODO` |
> | `two_factor` | string | `TODO` | `TODO` |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `activity[]` | array | `TODO` |
> | `timestamp` | number | `TODO` |


## Example
```
GET https://steamcommunity.com/market/itemordersactivity?country=NL&language=english&currency=3&item_nameid=176000861&two_factor=0
```
```json
{
    "success": 1,
    "activity": [],
    "timestamp": 0
}
```