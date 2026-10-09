# POST /api/bpeventbackground

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/bpeventbackground`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Always `false` |
> | `error` | string | The error message (e.g. `"access denied"`) |

## Example
```
POST https://store.steampowered.com/api/bpeventbackground { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": false,
    "error": "access denied"
}
```
