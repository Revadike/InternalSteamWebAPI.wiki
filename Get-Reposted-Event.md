# GET /events/ajaxgetrepostedevent

Returns the groups a partner event has already been reposted to, used by the partner event editor to track reposts of a source event.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetrepostedevent`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `source_clan_accountid` | number | Yes | The 32-bit account ID of the group |
> | `source_event_gid` | string | Yes | The 64-bit ID of the event |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `repost_clan_accountid[]` | array | Array of 32-bit account IDs of the groups the event was already reposted to |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://store.steampowered.com/events/ajaxgetrepostedevent?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&source_clan_accountid=31780023&source_event_gid=3059610062024562341
```
`TODO`
