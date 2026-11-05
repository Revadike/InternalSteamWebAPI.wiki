# POST /actions/StandardCommunityBan

Bans a user and deletes their comments. The request body is the serialized `#community_ban_form` dialog returned by `/actions/communitybandialog`, so it requires community moderator privileges.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/StandardCommunityBan`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `TODO` | `TODO` | `TODO` | The remaining fields are serialized from the `#community_ban_form` dialog returned by `/actions/communitybandialog` |

## Response
> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/actions/StandardCommunityBan { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 15
}
```
