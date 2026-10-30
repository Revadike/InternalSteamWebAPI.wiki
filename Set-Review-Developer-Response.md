# POST /userreviews/setdeveloperresponse/:recommendationid

Sets the developer response on a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/setdeveloperresponse/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `developer_response` | string | Yes | The developer response (maximum 8000 characters) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/userreviews/setdeveloperresponse/236692607 { developer_response: "Thanks for the feedback!", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
