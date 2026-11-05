# GET /actions/communitybandialog

Returns the HTML dialog in which a community moderator configures a ban for a user. The dialog's `#community_ban_form` is submitted to `/actions/StandardCommunityBan`.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/communitybandialog`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `steamid` | string | Yes | The 64-bit SteamID of the user to ban |

## Response
> ### 200 OK
> The response body is the HTML dialog containing the `#community_ban_form` form. Accounts without moderator privileges never receive this response.

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/actions/communitybandialog?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&steamid=76561197960287930
```
```json
{
    "success": 15
}
```
