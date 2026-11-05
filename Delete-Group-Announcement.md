# POST /gid/:clanid/announcements/ajaxdeleteannouncement/:gid

Deletes an announcement from a group. Requires permission to edit the group's announcements.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:clanid/announcements/ajaxdeleteannouncement/:gid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 64-bit SteamID of the group |
> | `:gid` | string | The 64-bit ID of the announcement |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
POST https://steamcommunity.com/gid/103582791461301431/announcements/ajaxdeleteannouncement/1234567890123456789 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 15,
    "msg": "user not logged in"
}
```
