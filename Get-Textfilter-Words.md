# GET /textfilter/ajaxgettextfiltercustomwords

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/textfilter/ajaxgettextfiltercustomwords`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `words` | object | The words |
> | `words.text_filter_custom_banned_words[]` | array | The custom banned words |
> | `words.text_filter_custom_clean_words[]` | array | The custom clean words |
> | `words.text_filter_words_revision` | number | The text filter words revision |

## Example
```
GET https://steamcommunity.com/textfilter/ajaxgettextfiltercustomwords
```
```json
{
    "success": 1,
    "words": {
        "text_filter_custom_banned_words": [],
        "text_filter_custom_clean_words": [
            "[1097910]",
            "MalikQayum@Testing",
            "MalikQayum@Testing1"
        ],
        "text_filter_words_revision": 1611657760
    }
}
```