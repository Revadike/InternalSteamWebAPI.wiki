# GET /broadcast/ajaxcheckbroadcast

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxcheckbroadcast`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `broadcastaccountid` | string | No | `TODO` |
> | `viewer_token` | string | No | The viewer token |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `steamid` | string | The 64-bit SteamID |
> | `ipaslong` | number | The IP address (as a long integer) |
> | `viewer_token` | string | The viewer token |
> | `cdn_auth_url_parameters` | object | The CDN auth URL parameters |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxcheckbroadcast?broadcastaccountid=1223113806&viewer_token=a0b1c2d3e4f5g6h7i8j9klmn&origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "success": 1,
    "steamid": "76561199183379534",
    "ipaslong": 1234567890,
    "viewer_token": "a0b1c2d3e4f5g6h7i8j9klmn",
    "cdn_auth_url_parameters": null
}
```