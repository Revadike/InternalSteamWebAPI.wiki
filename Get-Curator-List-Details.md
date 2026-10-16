# GET /curator/:clanid/admin/ajaxgetlistdetails

Returns the details of a single curator review list: its title, blurb, link, localization data and included apps.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxgetlistdetails`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `listid` | string | Yes | The unique identifier |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |
> | `curation_language` | number | The language |
> | `list_details` | object | The curator list details (`null` when the list does not exist) |
> | `list_details.listid` | string | The unique identifier |
> | `list_details.list_type` | number | The type |
> | `list_details.list_state` | number | The state |
> | `list_details.title` | string | The title |
> | `list_details.blurb` | string | The blurb |
> | `list_details.link` | string | The link |
> | `list_details.title_localization[]` | array | Array of localized titles |
> | `list_details.title_localization[].language` | string | The language code |
> | `list_details.title_localization[].localized_string` | string | The localized title |
> | `list_details.blurb_localization[]` | array | Array of localized blurbs |
> | `list_details.blurb_localization[].language` | string | The language code |
> | `list_details.blurb_localization[].localized_string` | string | The localized blurb |
> | `list_details.link_localization[]` | array | Array of localized links |
> | `list_details.link_localization[].language` | string | The language code |
> | `list_details.link_localization[].localized_string` | string | The localized link |
> | `list_details.apps[]` | array | The apps in the list |
> | `list_details.apps[].recommended_app` | object | The recommended app |
> | `list_details.apps[].recommended_app.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `list_details.list_jsondata` | object | JSON data of the list |

## Example
```
GET https://store.steampowered.com/curator/31780023/admin/ajaxgetlistdetails?listid=12345
```
```json
{
    "success": 9,
    "msg": "File was not found (9)",
    "curation_language": 0,
    "list_details": null
}
```
