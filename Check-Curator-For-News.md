# POST /curator/:clanid/admin/ajaxcheckfornews

Triggers an immediate check of the curator's RSS news feed for new posts.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxcheckfornews`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `gid` | string | Yes | The 64-bit ID of the RSS feed |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 500 Internal Server Error
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxcheckfornews { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", gid: "0" }
```
```json
{
    "success": 42,
    "msg": "Feature Unavailable"
}
```
