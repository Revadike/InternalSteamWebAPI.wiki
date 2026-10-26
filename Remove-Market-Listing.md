# POST /market/removelisting/:listingid

Removes a listing from the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/removelisting/:listingid`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:listingid` | number | The listing ID |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `message` | string | The error message |
> | `sessionid` | string | The value of the `sessionid` cookie |

## Example
```
POST https://steamcommunity.com/market/removelisting/999999 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
