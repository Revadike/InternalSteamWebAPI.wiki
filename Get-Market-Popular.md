# GET /market/popular

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/popular`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `country` | string | No | The country code of the region (e.g. `US`) |
> | `language` | string | No | The language in which the response will be displayed |
> | `currency` | string | No | The currency in which the response will be displayed |
> | `norender` | string | No | `TODO` |
> | `start` | string | No | The starting offset |
> | `count` | string | Yes | The number of items |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `stop` | boolean | Whether there are no more results |
> | `success` | boolean | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/market/popular?country=NL&language=english&currency=3&norender=1&start=0&count=98
```
```json
{
    "stop": true,
    "success": false
}
```