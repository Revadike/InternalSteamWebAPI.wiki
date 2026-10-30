# POST /userreviews/votetag/:recommendationid

Votes a tag on a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`, `store.steampowered.com`
>
> **Path**: `/userreviews/votetag/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `tagid` | number | Yes | The ID of the review tag |
> | `rateup` | boolean | Yes | `true` to vote for the tag, `false` to remove the vote |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/userreviews/votetag/236692607 { tagid: 1, rateup: true, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
