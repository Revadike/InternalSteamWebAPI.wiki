# POST /actions/ConvertHTMLToBBCode

Converts HTML content to BBCode.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/ConvertHTMLToBBCode`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `content` | string | Yes | The HTML content to convert |
> | `preserve_newlines` | number | No (default 0) | When `1`, newlines in the content are preserved |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `content` | string | The converted BBCode |
> | `had_html` | boolean | Whether the content contained HTML (`null` when it did not) |
>
> ### 400 Bad Request
> The response body is `null`.

## Example
```
POST https://steamcommunity.com/actions/ConvertHTMLToBBCode { content: "<b>Hello</b> world", preserve_newlines: 0 }
```
```json
{
    "content": "[b]Hello[\/b] world",
    "had_html": true
}
```
