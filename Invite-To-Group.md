# POST /actions/GroupInvite

Invites a user to a group.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/GroupInvite`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `group` | string | Yes | The 64-bit SteamID of the group |
> | `invitee` | string | Yes | The 64-bit SteamID of the user to invite |
> | `type` | string | Yes | Always `groupInvite` |
> | `json` | number | No | When `1`, the response is JSON instead of XML |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `results` | string | `OK` on success, otherwise the reason the invite failed |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `results` | string | The reason the invite failed |
> | `rgAccounts` | object | The invitees, keyed by their position in the request |
> | `rgAccounts.:index.persona` | string | HTML link of the invitee |
> | `rgAccounts.:index.strError` | string | The reason the invite to that invitee failed |
>
> ### 404 Not Found
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `results` | string | The reason the invite failed |

## Example
```
POST https://steamcommunity.com/actions/GroupInvite { group: "103582791474397691", invitee: "76561198042965266", json: 1, sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", type: "groupInvite" }
```
`TODO`
