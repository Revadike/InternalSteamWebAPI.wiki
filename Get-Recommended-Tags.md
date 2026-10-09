# GET /tagdata/recommendedtags

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/tagdata/recommendedtags`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]tagid` | number | The tag ID |
> | `[]name` | string | The name |

## Example
```
GET https://store.steampowered.com/tagdata/recommendedtags
```
```json
[
    {
        "tagid": 21,
        "name": "Adventure"
    },
    {
        "tagid": 122,
        "name": "RPG"
    },
    {
        "tagid": 3859,
        "name": "Multiplayer"
    },
    {
        "tagid": 1742,
        "name": "Story Rich"
    },
    {
        "tagid": 1775,
        "name": "PvP"
    },
    {
        "tagid": 4434,
        "name": "JRPG"
    },
    {
        "tagid": 113,
        "name": "Free to Play"
    },
    {
        "tagid": 4166,
        "name": "Atmospheric"
    },
    {
        "tagid": 4182,
        "name": "Singleplayer"
    },
    {
        "tagid": 19,
        "name": "Action"
    }
]
```