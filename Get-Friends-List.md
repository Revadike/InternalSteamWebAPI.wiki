# GET /textfilter/ajaxgetfriendslist

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/textfilter/ajaxgetfriendslist`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `friendslist` | object | `TODO` |
> | `friendslist.bincremental` | boolean | `TODO` |
> | `friendslist.friends[]` | array | The friends |
> | `friendslist.friends[].ulfriendid` | string | The 64-bit SteamID |
> | `friendslist.friends[].efriendrelationship` | number | `TODO` |

## Example
```
GET https://steamcommunity.com/textfilter/ajaxgetfriendslist
```
```json
{
    "success": 1,
    "friendslist": {
        "bincremental": false,
        "friends": [
            {
                "ulfriendid": "76561198042965266",
                "efriendrelationship": 3
            }
        ]
    }
}
```