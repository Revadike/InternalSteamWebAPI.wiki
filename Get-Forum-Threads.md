# GET /forum/:owner/General/render/:gidfeature

Returns the HTML of a forum's topic list. Used by the forum page's AJAX pagination.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/forum/:owner/General/render/:gidfeature`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:owner` | number | The 32-bit account ID of the group or app that owns the forum (e.g. `554111` for the TF2 forums) |
> | `:gidfeature` | string | The feature ID of the forum (`0` for General Discussions) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting offset |
> | `count` | number | No | The number of topics per page |
> | `extended_data` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `start` | number | The starting offset |
> | `total_count` | number | The total number of topics |
> | `topics_html` | string | HTML of the forum topics |

## Example
```
GET https://steamcommunity.com/forum/554111/General/render/0/?start=0&count=5
```
```json
{
    "success": 1,
    "start": 0,
    "total_count": 1251,
    "topics_html": "\n<div data-panel=\"{&quot;clickOnActivate&quot;:&quot;firstChild&quot;}\" role=\"button\" class=\"forum_topic  unread\" id=\"forum_General_554111_572678133316069661\"  data-gidforumtopic=\"572678133316069661\" ..."
}
```
