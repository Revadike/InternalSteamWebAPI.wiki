# GET /tagdata/recommendedtags
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/tagdata/recommendedtags`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | `TODO` |
> | `[]tagid` | number | `TODO` |
> | `[]name` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/tagdata/recommendedtags
```
```json
[
    {
        "tagid": 3859,
        "name": "Multiplayer"
    },
    {
        "tagid": 4182,
        "name": "Singleplayer"
    },
    {
        "tagid": 21,
        "name": "Adventure"
    },
    {
        "tagid": 1742,
        "name": "Story Rich"
    },
    {
        "tagid": 1685,
        "name": "Co-op"
    },
    {
        "tagid": 19,
        "name": "Action"
    },
    {
        "tagid": 4166,
        "name": "Atmospheric"
    },
    {
        "tagid": 492,
        "name": "Indie"
    },
    {
        "tagid": 4726,
        "name": "Cute"
    },
    {
        "tagid": 1695,
        "name": "Open World"
    }
]
```