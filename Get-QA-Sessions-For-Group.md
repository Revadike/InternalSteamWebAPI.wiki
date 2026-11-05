# GET /questions/:vanity_url/ajaxgetqandasforgroup

Returns all Q&A (question and answer) sessions of a group, used by the group's Q&A dashboard.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/questions/:vanity_url/ajaxgetqandasforgroup`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:vanity_url` | string | The vanity URL of the group |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `qandas[]` | array | Array of Q&A sessions |
> | `qandas[].gidSession` | string | The 64-bit ID of the Q&A session |
> | `qandas[].strName` | string | The name of the Q&A session |
> | `qandas[].rgQuestionGIDs[]` | array | Array of the 64-bit IDs of the questions in the session |
> | `qandas[].bUserCanModerate` | boolean | Whether the authenticated user can moderate questions in the session |
> | `qandas[].bUserCanAskQuestions` | boolean | Whether the authenticated user can ask questions in the session |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/questions/valve/ajaxgetqandasforgroup
```
```json
{
    "success": 15
}
```
