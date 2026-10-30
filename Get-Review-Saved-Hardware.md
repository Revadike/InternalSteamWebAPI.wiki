# GET /userreviews/ajaxgetsavedhardware

Returns the saved PC hardware configurations of the user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`, `store.steampowered.com`
>
> **Path**: `/userreviews/ajaxgetsavedhardware`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `saved_hardware[]` | array | The saved hardware configurations |
> | `saved_hardware[].friendly_name` | string | The name of the saved hardware configuration |
> | `saved_hardware[].hardware_id` | `TODO` | The ID of the saved hardware configuration |

## Example
```
GET https://steamcommunity.com/userreviews/ajaxgetsavedhardware
```
```json
{
    "success": 1,
    "saved_hardware": []
}
```
