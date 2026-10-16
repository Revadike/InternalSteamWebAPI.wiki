# GET /gameexplorer/exploreplayedlist

Returns the apps the current user has played, as used by the internal "game mixer" experiment.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/gameexplorer/exploreplayedlist`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `appids[]` | number[] | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `names[]` | string[] | Array of app names matching `appids` |

## Example
```
GET https://store.steampowered.com/gameexplorer/exploreplayedlist?sessionid=a0b1c2d3e4f5g6h7i8j9klmn
```
```json
{
    "appids": [],
    "names": []
}
```
