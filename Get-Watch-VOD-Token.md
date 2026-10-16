# GET /actions/ajaxgetwatchvodtoken

Returns a WebAPI token used to authenticate video bookmark sync while watching VODs.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`, `steamcommunity.com`
> 
> **Path**: `/actions/ajaxgetwatchvodtoken`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `webapi_token` | string | The token used to authenticate the WebAPI transport for video bookmarks |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://store.steampowered.com/actions/ajaxgetwatchvodtoken
```
```json
{
    "success": 1,
    "webapi_token": "a0b1c2d3e4f5g6h7i8j9klmn"
}
```
