# GET /gid/:groupid/announcements/ajaxgetlocalization/:gid

Returns the localized bodies of a group announcement.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/announcements/ajaxgetlocalization/:gid`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | string | The 64-bit SteamID of the group |
> | `:gid` | string | The 64-bit ID of the announcement |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `localization` | object | The localized announcement bodies, keyed by language |
>
> ### 401 Unauthorized
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/103582791461301431/announcements/ajaxgetlocalization/3059610062024562342
```
`TODO`
