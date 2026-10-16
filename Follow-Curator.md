# POST /curators/ajaxfollow

Follows or unfollows a Steam Curator.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curators/ajaxfollow`
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanid` | number | Yes | The 32-bit account ID of the group |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `follow` | number | No | `1` to follow the curator, `0` to unfollow (default `1`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `nSaleTaskCompleted` | number | Whether the "Follow a Curator" Steam task was completed |

> ### 400 Bad Request
> The response body is `{"success": 8, "msg": "invalid parameter"}` when the required `clanid` field is omitted.

## Example
```
POST https://store.steampowered.com/curators/ajaxfollow { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", follow: 1 }
```
```json
{
    "success": 8,
    "msg": "invalid parameter"
}
```
