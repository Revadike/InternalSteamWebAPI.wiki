# POST /questions/:vanity_url/ajaxmoderatequestion/:gidsession

Shows or hides a question in a Q&A (question and answer) session of a group. Requires permission to moderate the group's Q&A session.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/questions/:vanity_url/ajaxmoderatequestion/:gidsession`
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
> | `gidquestion` | string | Yes | The 64-bit ID of the question |
> | `action` | string | Yes | The moderation action: <br><ul><li>`show` = makes the question visible</li><li>`hide` = hides the question</li></ul> |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/questions/valve/ajaxmoderatequestion/1234567890 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", gidquestion: "1234567890123456789", action: "show" }
```
```json
{
    "success": 15
}
```
