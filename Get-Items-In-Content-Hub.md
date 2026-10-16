# GET /saleaction/ajaxgetitemsincontenthub

Returns the Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) (as strings) of the items currently on sale within a content hub.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetitemsincontenthub`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | Yes | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `hubtype` | string | Yes | The content hub type (e.g. `games`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) currently on sale in the content hub (as strings) |

> ### 500 Internal Server Error
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message (`Invalid country code.` when `cc` is missing or invalid; `Invalid content hub.` when `hubtype` is missing or invalid) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetitemsincontenthub?cc=US&l=english&hubtype=games
```
```json
{
    "success": 1,
    "appids": [
        "730",
        "578080",
        "570",
        "1867240",
        "1172470",
        "1808500",
        "892970",
        "2507950",
        "252490",
        "1973530",
        "230410",
        "2868840",
        "413150",
        "236390",
        "2767030",
        "359550",
        "292030",
        "3419430",
        "2357570",
        "1203220"
    ]
}
```
