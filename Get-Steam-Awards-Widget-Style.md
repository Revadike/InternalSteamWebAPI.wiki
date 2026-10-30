# GET /steamawards/ajaxgetwidgetstyle

Returns the styling of the Steam Awards widget.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/steamawards/ajaxgetwidgetstyle`

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `strBackgroundColor` | string | The background color (CSS color name) |
> | `strBackgroundImageURL` | string | URL of the background image |
> | `strTrophyImageURL` | string | URL of the trophy image |
> | `strButtonColor` | string | The button color (CSS color name) |
> | `strTextColor` | string | The text color (CSS color name) |
>
> ### 404 Not Found
> The response body is an HTML error page; the endpoint only accepts `GET`.

## Example
```
GET https://store.steampowered.com/steamawards/ajaxgetwidgetstyle
```
```json
{
    "strBackgroundColor": "red",
    "strBackgroundImageURL": "https://cdn.fastly.steamstatic.com/store/promo/steamawards2025/header_notrophy.webp",
    "strTrophyImageURL": "https://cdn.fastly.steamstatic.com/store/promo/steamawards2025/trophy_220.png?v=1",
    "strButtonColor": "blue",
    "strTextColor": "white"
}
```
