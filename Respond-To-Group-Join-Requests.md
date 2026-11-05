# POST /gid/:groupid/joinRequestsManage

Approves or denies requests to join a restricted group.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/joinRequestsManage`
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
> | `bapprove` | number | Yes | `1` to approve the requests, `0` to deny them |
> | `rgAccounts[]` | array | Yes | The Steam account numbers of the users whose requests are responded to; omitted when `action` is `bulkrespond` |
> | `action` | string | No | When `bulkrespond`, responds to every pending request |
> | `json` | number | No | Has no effect on the response |

## Response
> ### 200 OK
> The response body is the [EResult](https://steamapi.xpaw.me/steam_api.proto?s=steamnetworkingsocketsclient&t=EResult) as a bare number, `1` when the requests were processed.
>
> An account that may not manage the group's join requests receives an HTML error page instead.

## Example
```
POST https://steamcommunity.com/gid/103582791474397691/joinRequestsManage { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", bapprove: 1, "rgAccounts[]": "76561198042965266", json: 1 }
```
`TODO`
