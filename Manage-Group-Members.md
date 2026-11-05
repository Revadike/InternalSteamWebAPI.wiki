# POST /gid/:groupid/membersManage

Kicks a member from a group or changes their rank.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/membersManage`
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
> | `action` | string | Yes | The operation: `kick` removes the member and answers with the group members page, `toggleRank` promotes or demotes them and answers with XML |
> | `memberId` | string | Yes | The 64-bit SteamID of the member |
> | `xml` | number | No | When `1`, the response is XML; only for `toggleRank` |
> | `queryString` | string | No | Always empty |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `results` | string | `OK` on success, otherwise the error message |
> | `steamId` | string | The 64-bit SteamID of the member whose rank changed |
>
> An account that may not manage the group's members receives an HTML error page instead.

## Example
```
POST https://steamcommunity.com/gid/103582791474397691/membersManage { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", action: "toggleRank", memberId: "76561198042965266", xml: 1 }
```
`TODO`
