# GET /actions/EmoticonList

Returns the emoticon codes that the current user can insert into chat and comments.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/EmoticonList`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | Array of emoticon codes, each written as `:name:` |
> 
> Anonymous requests receive an empty array.

## Example
```
GET https://steamcommunity.com/actions/EmoticonList
```
```json
[
    ":steambored:",
    ":steamfacepalm:",
    ":steamhappy:",
    ":steammocking:",
    ":steamsad:",
    ":steamsalty:",
    ":steamthis:",
    ":steamthumbsdown:",
    ":steamthumbsup:"
]
```
