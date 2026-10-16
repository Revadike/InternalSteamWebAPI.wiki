# POST /curator/:clanid/admin/ajaxmanagerssfeed

Creates or updates the curator's RSS news feed, used to automatically post news to the curator page.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxmanagerssfeed`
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
> | `gid` | string | Yes | The 64-bit ID of the RSS feed (empty when creating a new feed) |
> | `lang` | string | Yes | Language |
> | `rss_url` | string | Yes | The RSS feed URL |
> | `polling_interval` | string | Yes | The polling interval in seconds |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `gid` | string | The 64-bit ID of the RSS feed |

> ### 500 Internal Server Error
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxmanagerssfeed { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", gid: "0", lang: "english", rss_url: "https://example.com/feed", polling_interval: "300" }
```
```json
{
    "success": 42,
    "msg": "Feature Unavailable"
}
```
