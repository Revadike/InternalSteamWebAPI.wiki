# GET /creatorhome/:clanid/ajaxadmingetapps

Returns the apps linked to a creator home.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/creatorhome/:clanid/ajaxadmingetapps`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | `TODO` |

## Example
```
GET https://steamcommunity.com/creatorhome/31780023/ajaxadmingetapps
```
```json
[]
```
