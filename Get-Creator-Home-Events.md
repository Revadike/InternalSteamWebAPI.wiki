# GET /curator/:clanid/admin/ajaxgetcreatorhomeevents

Returns the 64-bit event IDs of the creator's draft and hidden partner events, for the creator home event-link editor.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxgetcreatorhomeevents`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `creatorhome_event_gids[]` | array | Array of 64-bit IDs of the creator's draft and hidden partner events |

## Example
```
GET https://store.steampowered.com/curator/31780023/admin/ajaxgetcreatorhomeevents?l=english
```
`TODO`
