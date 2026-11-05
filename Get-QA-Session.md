# GET /questions/:vanity_url/ajaxgetqandasession/:gidsession

Returns one Q&A (question and answer) session of a group together with its questions. This is the anonymous form of the endpoint; see `ajaxgetqandasessionforuser` for the per-user variant.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/questions/:vanity_url/ajaxgetqandasession/:gidsession`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:vanity_url` | string | The vanity URL of the group |
> | `:gidsession` | string | The 64-bit ID of the Q&A session |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `qanda` | object | The Q&A session |
> | `qanda.gidSession` | string | The 64-bit ID of the Q&A session |
> | `qanda.strName` | string | The name of the Q&A session |
> | `qanda.rgQuestionGIDs[]` | array | Array of the 64-bit IDs of the questions in the session |
> | `qanda.bUserCanModerate` | boolean | Whether the authenticated user can moderate questions in the session |
> | `qanda.bUserCanAskQuestions` | boolean | Whether the authenticated user can ask questions in the session |
> | `questions[]` | array | Array of the questions in the session |
> | `questions[].gidQuestion` | string | The 64-bit ID of the question |
> | `questions[].posterAccountID` | number | The 32-bit account ID of the user who asked the question |
> | `questions[].eState` | number | The moderation state: <br><ul><li>`0` = new (posted, not yet reviewed)</li><li>`1` = moderated (visible, not yet answered)</li><li>`2` = answered</li><li>`3` = hidden</li></ul> |
> | `questions[].strQuestionText` | string | The question text |
> | `questions[].nVoteCount` | number | The number of votes the question received |
> | `questions[].bUserUpVoted` | boolean | Whether the authenticated user upvoted the question |
> | `questions[].rtPostTime` | number | Unix timestamp when the question was posted |
> | `questions[].rtAnswerTime` | number | Unix timestamp when the question was answered (`0` when unanswered) |
> | `questions[].strAnswerText` | string | The answer text (empty when unanswered) |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code: <br><ul><li>`2` = missing Q&A session ID</li><li>`8` = malformed Q&A session ID</li><li>`42` = Q&A session not found</li></ul> |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/questions/valve/ajaxgetqandasession/1234567890
```
```json
{
    "success": 42,
    "msg": "Could not find Q&A 1234567890"
}
```
