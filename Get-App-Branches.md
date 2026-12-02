# GET /gid/:groupid/ajaxgetappbranches

Returns the depot branches (builds) of an app, used by the community event editor to associate a build with a partner event, and requires Steamworks partner access to the app. Also accepts `/ogg/:appid/ajaxgetappbranches` (the AppID form used by the event editor).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxgetappbranches`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 32-bit account ID of the group |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `branches[]` | array | Array of depot branches |
> | `branches[].branch` | string | The name of the branch (empty string for the default branch) |
> | `branches[].build_id` | number | The build ID of the branch |
> | `branches[].date` | number | Unix timestamp when the build was set on the branch |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/gid/31780023/ajaxgetappbranches
```
`TODO`
