# POST /curator/:clanid/admin/ajaxcreatereview/

Creates a curator review (recommendation) for an app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxcreatereview/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `blurb` | string | No | The blurb/review text |
> | `link_url` | string | No | The link URL |
> | `recommendation_state` | number | No | The recommendation state (`0` = recommended, `1` = not recommended, `2` = informational) |
> | `received_compensation` | number | No | Whether the curator received compensation |
> | `received_for_free` | number | No | Whether the curator received the game for free |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxcreatereview/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", appid: 440, recommendation_state: 0 }
```
`TODO`
