# GET /curator/:clanid/admin/ajaxgetrecbyapps

Returns the curator's recommendation (review) for one or more apps, used by the curator event editor.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxgetrecbyapps`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | array | Yes | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) (sent as repeated `appids[]` parameters) |
> | `cc` | string | No | Country code |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `rec_app[]` | array | The curator's recommendations for the requested apps |
> | `rec_app[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rec_app[].link_url` | string | The link URL |
> | `rec_app[].blurb` | string | The blurb |
> | `rec_app[].time_recommended` | number | Unix timestamp when the app was recommended |
> | `rec_app[].recommendation_state` | number | The recommendation state |

## Example
```
GET https://store.steampowered.com/curator/31780023/admin/ajaxgetrecbyapps?appids[]=440&appids[]=570&cc=US&l=english
```
```json
{
    "success": 1,
    "rec_app": []
}
```
