# GET /textfilter/ajaxgetcommunitypreferences

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/textfilter/ajaxgetcommunitypreferences`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `preferences` | object | `TODO` |
> | `preferences.hide_adult_content_violence` | number | `TODO` |
> | `preferences.hide_adult_content_sex` | number | `TODO` |
> | `preferences.parenthesize_nicknames` | number | `TODO` |
> | `preferences.text_filter_setting` | number | `TODO` |
> | `preferences.text_filter_ignore_friends` | number | `TODO` |
> | `preferences.text_filter_words_revision` | number | `TODO` |
> | `preferences.timestamp_updated` | number | `TODO` |


## Example
```
GET https://steamcommunity.com/textfilter/ajaxgetcommunitypreferences
```
```json
{
    "success": 1,
    "preferences": {
        "hide_adult_content_violence": 0,
        "hide_adult_content_sex": 0,
        "parenthesize_nicknames": 0,
        "text_filter_setting": 3,
        "text_filter_ignore_friends": 1,
        "text_filter_words_revision": 1611657760,
        "timestamp_updated": 1611655504
    }
}
```