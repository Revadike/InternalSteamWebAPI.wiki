# GET /tagdata/myfrequenttags

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/tagdata/myfrequenttags`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]tagid` | number | The tag ID |
> | `[]name` | string | The name |
> | `[]count` | number | The number of items |

## Example
```
GET https://store.steampowered.com/tagdata/myfrequenttags
```
```json
[
    {
        "tagid": 176981,
        "name": "Battle Royale",
        "count": 2
    },
    {
        "tagid": 20571,
        "name": "Wildlife",
        "count": 2
    },
    {
        "tagid": 1685,
        "name": "Co-op",
        "count": 2
    }
]
```