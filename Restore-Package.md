# POST /wizard/AjaxDoPackageRestore

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `help.steampowered.com`
> 
> **Path**: `/wizard/AjaxDoPackageRestore`
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `packageid` | number | Yes | The Steam PackageID |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `wizard_ajax` | number \| boolean | No | Set to `1`/`true` when the request is made via the wizard AJAX handler |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `hash` | string | The next wizard page |
> | `success` | boolean | `true` if successful, `false` otherwise |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://help.steampowered.com/wizard/AjaxDoPackageRestore { packageid: 469, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "hash": "HelpPackageRestored?appid=0&packageid=469",
    "success": true
}
```