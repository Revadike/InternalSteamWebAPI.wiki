# GET /broadcast/getbroadcastviewers

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/broadcast/getbroadcastviewers/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `chatid` | string | No | The chat ID |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | string | Yes | The number of items |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/broadcast/getbroadcastviewers/?chatid=8680475831958003249&sessionid=a0b1c2d3e4f5g6h7i8j9klmn&count=1000
```
```json
{
    "success": 21
}
```