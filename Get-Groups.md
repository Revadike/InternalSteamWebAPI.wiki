# GET /profiles/:steamid/ajaxgroupinvite

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/profiles/:steamid/ajaxgroupinvite`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `select_primary` | string | No | `TODO` |
> | `json` | string | No | Whether to return JSON (`1`) instead of HTML |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]steamid` | string | The 64-bit SteamID |
> | `[]name` | string | The name |
> | `[]avatarHash` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/id/revadike/ajaxgroupinvite?select_primary=1&json=1
```
```json
[
    {
        "steamid": "103582791461301431",
        "name": "Revadike",
        "avatarHash": "26f93d86a45862bd1cec7c85be6bea91a72c04f3"
    }
]
```