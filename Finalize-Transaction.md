# POST /api/finalizetransaction

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/finalizetransaction`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `transid` | string | Yes | The transaction ID to finalize |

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
POST https://store.steampowered.com/api/finalizetransaction { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", transid: "5405998248779196793" }
```
```json
{
    "success": false,
    "error": "access denied"
}
```
