# GET /market/getbuyorderstatus

Returns the status of a buy order on the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/getbuyorderstatus/`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `buy_orderid` | number | Yes | The buy order ID |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1` = found) |
> | `purchased` | boolean | Whether the buy order was purchased |
> | `quantity_remaining` | number | The remaining quantity |
> | `purchases[]` | array | Purchase details when the buy order is filled |

> ### 400 Bad Request
> The response body is `[]`.

## Example
```
GET https://steamcommunity.com/market/getbuyorderstatus/?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&buy_orderid=1
```
`TODO`
