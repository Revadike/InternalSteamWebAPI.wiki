# GET /actions/ajaxgetuserpartnerinfo

Returns the Steamworks partner information for the given account.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/ajaxgetuserpartnerinfo`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `accountid` | number | Yes | The 32-bit account ID of the user |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `partners[]` | array | Array of partner objects the account is a member of |
> | `partners[].partnerid` | number | The partner ID |
>
> ### 400 Bad Request
> Returned when the request is not authenticated or the `accountid` parameter is missing.
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `8` |

## Example
```
GET https://steamcommunity.com/actions/ajaxgetuserpartnerinfo?accountid=825837603&origin=https://steamcommunity.com
```
```json
{
    "success": 1,
    "partners": []
}
```
