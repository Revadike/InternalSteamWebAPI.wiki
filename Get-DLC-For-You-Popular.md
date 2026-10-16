# GET /contenthub/ajaxgetdlcforyoupopular

Returns popular DLC-for-you recommendations based on the account's played games (a Solr error is returned for accounts with no recorded playtime).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxgetdlcforyoupopular`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `TODO` | `TODO` | `TODO` |

> ### 500 Internal Server Error
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`2` on failure) |
> | `err_msg` | string | The error message (a Solr syntax error raised when the account has no recorded playtime, leaving the `parentappid` list empty) |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetdlcforyoupopular
```
`TODO`
