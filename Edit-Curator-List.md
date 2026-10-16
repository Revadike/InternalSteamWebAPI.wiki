# POST /curator/:clanid/admin/ajaxeditlist/

Creates or updates a curator review list.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxeditlist/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `listid` | string | Yes | The unique identifier of the list |
> | `title` | string | No | The title |
> | `blurb` | string | No | The blurb |
> | `state` | string | No | The visibility state of the list |
> | `appids` | string | No | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `type` | string | No | The type |
> | `background` | string | No | The background image |
> | `listtileimage` | string | No | The list tile image |
> | `order` | number | No | The sort order |
> | `showtitleanddesc` | number | No | When `1`, show the title and description |
> | `page_bg_offset` | string | No | The page background offset |
> | `title_blurb_locs` | string | No | JSON-encoded string of localized titles and blurbs |
> | `sale_event_gid` | string | No | The 64-bit ID of the sale event |
> | `article_link` | string | No | The article link |
> | `video_link` | string | No | The video link |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `listid` | string | The unique identifier of the list (echoed on create) |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxeditlist/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
