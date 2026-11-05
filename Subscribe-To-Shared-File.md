# POST /comment/PublishedFile_Public/subscribe/:steamid/:sharedfileid/

Subscribes to the comment thread of a published file.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/comment/PublishedFile_Public/subscribe/:steamid/:sharedfileid/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | number | The 64-bit SteamID of the file's owner |
> | `:sharedfileid` | string | The 64-bit ID of the published file |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | number | No | The number of comments requested alongside the subscription (`10`) |

## Response
> ### 403 Forbidden
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code: `15` (`AccessDenied`) for an account that may not subscribe, `21` (`NotLoggedOn`) without a session |

## Example
```
POST https://steamcommunity.com/comment/PublishedFile_Public/subscribe/76561198042965266/1234567890/ { count: 10, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
