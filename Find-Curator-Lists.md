# GET /curators/ajaxfindcuratorlists

Finds the curator lists associated with a sale event.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curators/ajaxfindcuratorlists`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clan_account_id` | number | No | The 32-bit account ID of the group |
> | `clan_event_gid` | string | No | The 64-bit ID of the clan event |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `matches[]` | array | The matching curator lists (omitted when there are no matches) |
> | `matches[].clan_account_id` | number | The 32-bit account ID of the group |
> | `matches[].curation_language` | number | The language |
> | `matches[].multi_detail_lists[]` | array | The lists of the group |
> | `matches[].multi_detail_lists[].listid` | string | The unique identifier |
> | `matches[].multi_detail_lists[].list_type` | number | The type |
> | `matches[].multi_detail_lists[].list_state` | number | The state |
> | `matches[].multi_detail_lists[].title` | string | The title |
> | `matches[].multi_detail_lists[].blurb` | string | The blurb |
> | `matches[].multi_detail_lists[].link` | string | The link |
> | `matches[].multi_detail_lists[].apps[]` | array | The apps in the list |
> | `matches[].multi_detail_lists[].apps[].recommended_app` | object | The recommended app |
> | `matches[].multi_detail_lists[].apps[].recommended_app.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `matches[].multi_detail_lists[].apps[].recommended_app.link_url` | string | The link URL |
> | `matches[].multi_detail_lists[].apps[].recommended_app.blurb` | string | The blurb |
> | `matches[].multi_detail_lists[].apps[].recommended_app.time_recommended` | number | Unix timestamp when the app was recommended |
> | `matches[].multi_detail_lists[].apps[].recommended_app.recommendation_state` | number | The recommendation state |
> | `matches[].multi_detail_lists[].sale_clan_steamid` | string | The 64-bit SteamID of the group |
> | `matches[].multi_detail_lists[].sale_clan_event_gid` | string | The 64-bit ID of the clan event |
> | `matches[].multi_detail_lists[].list_jsondata` | object | JSON data of the list |

## Example
```
GET https://store.steampowered.com/curators/ajaxfindcuratorlists?clan_account_id=36135791&clan_event_gid=4183265241952887144&origin=https%3A%2F%2Fstore.steampowered.com
```
```json
{
    "success": 1
}
```
