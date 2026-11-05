# POST /trade/new/acknowledge

Acknowledges the notice shown on the new trade page for the logged-in account.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/trade/new/acknowledge`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `message` | number | Yes | Always `1` |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The acknowledged notices, empty in every observed response |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message |

## Example
```
POST https://steamcommunity.com/trade/new/acknowledge { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", message: 1 }
```
```json
[]
```
