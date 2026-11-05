# POST /gid/:groupid/announcements

Creates or updates a group announcement.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/announcements`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 64-bit SteamID of the group |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `action` | string | Yes | The operation: `post` to create an announcement, `update` to edit one |
> | `gid` | string | Yes | The 64-bit ID of the announcement to update; only for `update` |
> | `headline` | string | Yes | The announcement headline |
> | `body` | string | Yes | The announcement content (BBCode) |
> | `languages[0][headline]` | string | Yes | The headline in the announcement's primary language |
> | `languages[0][body]` | string | Yes | The content in the announcement's primary language |
> | `languages[0][updated]` | number | No | When `1`, marks the primary language as updated; only for `update` |
> | `is_hidden` | string | No | When `is_hidden`, the announcement is only visible to group members |

## Response
> ### 200 OK
> Returns an HTML error page when the request is rejected, for example when `sessionID` is missing, when `gid` is omitted for `update`, or when the account cannot use the feature.

## Example
```
POST https://steamcommunity.com/gid/103582791474397691/announcements { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", action: "post", headline: "Announcement headline", body: "Announcement content", "languages[0][headline]": "Announcement headline", "languages[0][body]": "Announcement content" }
```
`TODO`
