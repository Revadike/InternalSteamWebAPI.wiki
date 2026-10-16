# POST /curator/:clanid/admin/ajaxrespondoffer

Responds to a publisher's offer to review an app (accept, decline or ignore).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxrespondoffer`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanid` | number | Yes | The 32-bit account ID of the group |
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `action` | string | Yes | The action to perform on the offer (`accept`, `decline` or `ignore`) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1` = handled) |
> | `message` | string | The error/status message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxrespondoffer { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", clanid: 31780023, appid: 440, action: "accept" }
```
`TODO`
