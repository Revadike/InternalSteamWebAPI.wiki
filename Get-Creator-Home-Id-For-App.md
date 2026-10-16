# GET /events/ajaxgetcreatorhomeidforapp

Returns the creator homes (developers, publishers and curators) associated with an app, including hidden ones, and requires Steamworks app edit marking rights for the app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetcreatorhomeidforapp`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `creator_list[]` | array | Array of creator home entries for the app |
> | `creator_list[].clan_account_id` | number | The 32-bit account ID of the group |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message |

## Example
```
GET https://store.steampowered.com/events/ajaxgetcreatorhomeidforapp?appid=440
```
`TODO`
