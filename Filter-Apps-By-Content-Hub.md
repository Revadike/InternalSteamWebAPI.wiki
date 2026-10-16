# GET /contenthub/ajaxfilterappsbycontenthub

Filters a list of apps against a content hub and returns the AppIDs that belong to the hub.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxfilterappsbycontenthub`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `hubtype` | string | No | The content hub type (e.g. `games`) |
> | `category` | string | No | The content hub category |
> | `tagid` | number | No | The content hub tag ID |
> | `prune_list_optin_name` | string | No | The name of an opt-in list to prune from the results |
> | `optin_tagid` | number | No | The tag ID of the opt-in |
> | `optin_prune_tagid` | number | No | The tag ID of the opt-in list to prune |
> | `optin_only` | boolean | No | When `true`, only return opted-in items |
> | `applist` | string | No | CSV of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) to filter |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | The Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) from `applist` that match the content hub filter |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxfilterappsbycontenthub?hubtype=games&applist=440,570,730,271590
```
```json
{
    "success": 1,
    "appids": [
        570,
        730,
        440
    ]
}
```
