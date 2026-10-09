# GET /textfilter/ajaxgetcommunitypreferences

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/textfilter/ajaxgetcommunitypreferences`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `preferences` | object | The preferences |
> | `preferences.hide_adult_content_violence` | number | Whether to hide adult content with violence |
> | `preferences.hide_adult_content_sex` | number | Whether to hide adult content with sex |
> | `preferences.parenthesize_nicknames` | number | Whether to parenthesize nicknames |
> | `preferences.text_filter_setting` | number | The text filter setting |
> | `preferences.text_filter_ignore_friends` | number | Whether friends are ignored by the text filter |
> | `preferences.text_filter_words_revision` | number | The text filter words revision |
> | `preferences.timestamp_updated` | number | Unix timestamp of the last update |

## Example
```
GET https://steamcommunity.com/textfilter/ajaxgetcommunitypreferences
```
```json
{
    "success": 1,
    "preferences": {
        "parenthesize_nicknames": 1,
        "text_filter_setting": 3,
        "text_filter_ignore_friends": 1,
        "text_filter_words_revision": 0,
        "timestamp_updated": 1608842571
    }
}
```