# GET /market/actions (SearchDescriptions)

Searches item descriptions.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | Always `SearchDescriptions` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | object | Yes | The search query |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data` | object | The search result, or `null` when no descriptions match |
> | `data.start` | number | The index of the first result |
> | `data.total_count` | number | The total number of results |
> | `data.grouping` | number | The grouping mode |
> | `data.facets[]` | array | The facet counts |
> | `data.results[]` | array | The results |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=SearchDescriptions&qp=%5B%7B%22strQuery%22%3A%22AK-47%22%2C%22appid%22%3A730%2C%22count%22%3A10%2C%22start%22%3A0%2C%22sort%22%3A0%2C%22direction%22%3A0%7D%5D
```
```json
{
    "data": null
}
```
