# POST /questions/:vanity_url/ajaxaskquestion/:gidsession

Posts a question to a Q&A (question and answer) session of a group. The question starts in the `0` (new) moderation state and only becomes visible once a moderator shows it.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/questions/:vanity_url/ajaxaskquestion/:gidsession`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:vanity_url` | string | The vanity URL of the group |
> | `:gidsession` | string | The 64-bit ID of the Q&A session |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `question` | string | Yes | The question text |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `gidQuestion` | string | The 64-bit ID of the new question |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/questions/valve/ajaxaskquestion/1234567890 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", question: "When is the next update?" }
```
```json
{
    "success": 15
}
```
