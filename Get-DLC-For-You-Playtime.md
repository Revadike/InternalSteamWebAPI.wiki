# GET /contenthub/ajaxgetdlcforyouplaytime

Returns the DLC-for-you playtime data for the authenticated account (empty for accounts with no recorded playtime).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxgetdlcforyouplaytime`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `playtime[]` | array | The playtime data (empty `[]` observed for an account with no recorded playtime) |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetdlcforyouplaytime
```
```json
{
    "success": 1,
    "playtime": []
}
```
