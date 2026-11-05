# GET /questions/:vanity_url/ajaxgetqandasessionforuser/:gidsession

Returns one Q&A (question and answer) session of a group together with its questions, resolved for the authenticated user. It returns the same payload as `ajaxgetqandasession`, with the per-user fields (`bUserUpVoted`, `bUserCanModerate`, `bUserCanAskQuestions`) filled in.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/questions/:vanity_url/ajaxgetqandasessionforuser/:gidsession`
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

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/questions/valve/ajaxgetqandasessionforuser/1234567890
```
```json
{
    "success": 15
}
```
