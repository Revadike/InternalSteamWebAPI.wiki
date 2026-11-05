# POST /comment/PublishedFile_Public/unsubscribe/:steamid/:sharedfileid/

Unsubscribes from the comment thread of a published file.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/comment/PublishedFile_Public/unsubscribe/:steamid/:sharedfileid/`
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
> | `count` | number | No | The number of comments requested alongside the unsubscription (`10`) |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1`), or the error code (`29` = `DuplicateRequest` when there was nothing to unsubscribe from) |

## Example
```
POST https://steamcommunity.com/comment/PublishedFile_Public/unsubscribe/76561198042965266/1234567890/ { count: 10, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
