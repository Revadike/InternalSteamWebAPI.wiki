# GET /auction/ajaxgetgoovalueforitemtype/

Returns the value in Gems ("goo") of the given item type for the given app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/auction/ajaxgetgoovalueforitemtype/`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `item_type` | number | No | The item type |
> | `border_color` | number | No | The border color of the item |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `goo_value` | string | The value of the item in Gems (as a string) |

## Example
```
GET https://steamcommunity.com/auction/ajaxgetgoovalueforitemtype/
```
```json
{
    "success": 1,
    "goo_value": "0"
}
```
