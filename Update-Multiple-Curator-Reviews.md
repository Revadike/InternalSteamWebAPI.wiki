# POST /curator/:clanid/admin/ajaxupdatemultiplecurations/

Bulk-updates multiple curator reviews at once.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatemultiplecurations/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | array | Yes | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) to update |
> | `recommendation_state` | number | No | The recommendation state (`0` = recommended, `1` = not recommended, `2` = informational) |
> | `blurb` | string | No | The blurb/review text |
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
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatemultiplecurations/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
