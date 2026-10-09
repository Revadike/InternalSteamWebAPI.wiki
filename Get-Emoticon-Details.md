# GET /economy/emoticonhoverjson/:emoticon_name

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com` or `community.akamai.steamstatic.com`
> 
> **Path**: `/economy/emoticonhoverjson/:emoticon_name`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:emoticon_name` | string | The name of the emoticon (without the colons) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `app_name` | string | The app name |
> | `url` | string | The URL |

## Example
```
GET https://community.akamai.steamstatic.com/economy/emoticonhoverjson/steamthumbsdown?l=english&origin=https://steamcommunity.com/
```
```json
{
    "appid": 753,
    "app_name": "Steam",
    "url": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADYAAAA2CAYAAACMRWrdAAAACXBIWXMAAAsTAAALEwEAmpwYAAAFyGlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSLvu78iIGlkPSJXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQiPz4gPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iQWRvYmUgWE1QIENvcmUgNi4wLWMwMDIgNzkuMTY0NDYwLCAyMDIwLzA1LzEyLTE2OjA0OjE3ICAgICAgICAiPiA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiPiA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtbG5zOnhtcE1NPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvbW0vIiB4bWxuczpzdEV2dD0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL3NUeXBlL1Jlc291cmNlRXZlbnQjIiB4bWxuczpkYz0iaHR0cDovL3B1cmwub3JnL2RjL2VsZW1lbnRzLzEuMS8iIHhtbG5zOnBob3Rvc2hvcD0iaHR0cDovL25zLmFkb2JlLmNvbS9waG90b3Nob3AvMS4wLyIgeG1wOkNyZWF0b3JUb29sPSJBZG9iZSBQaG90b3Nob3AgMjEuMiAoV2luZG93cykiIHhtcDpDcmVhdGVEYXRlPSIyMDIwLTEyLTExVDEzOjQxOjA3LTA4OjAwIiB4bXA6TWV0YWRhdGFEYXRlPSIyMDIwLTEyLTExVDEzOjQxOjA3LTA4OjAwIiB4bXA6TW9kaWZ5RGF0ZT0iMjAyMC0xMi0xMVQxMzo0MTowNy0wODowMCIgeG1wTU06SW5zdGFuY2VJRD0ieG1wLmlpZDoxMmRjYmQ4MC02YTUxLWVlNGUtODYxNy1lYTAzYmI2YjM3NTYiIHhtcE1NOkRvY3VtZW50SUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo5ZmRjNzIzZi1hMTc3LTY1NGMtYjg0NC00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"
}
```