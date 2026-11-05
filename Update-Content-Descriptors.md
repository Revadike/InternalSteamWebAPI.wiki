# POST /sharedfiles/ajaxupdatecontentdescriptors/

Replaces the mature-content descriptors of a Workshop item owned by the current user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/sharedfiles/ajaxupdatecontentdescriptors/`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `publishedfileid` | string | Yes | The published file ID |
> | `add[]` | number | No | Array of descriptor IDs to apply<br><ul><li>`1` = Some Nudity or Sexual Content</li><li>`2` = Frequent Violence or Gore</li><li>`3` = Adult Only Sexual Content</li><li>`4` = Frequent Nudity or Sexual Content</li><li>`5` = General Mature Content</li></ul> |
> | `remove[]` | number | No | Array of descriptor IDs to clear from the item |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful<br><ul><li>`1` = success</li><li>`15` = the current user does not own the item or lacks permission</li></ul> |

## Example
```
POST https://steamcommunity.com/sharedfiles/ajaxupdatecontentdescriptors/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", publishedfileid: "155101824", add[]: 1, remove[]: 2 }
```
```json
{
    "success": 15
}
```
