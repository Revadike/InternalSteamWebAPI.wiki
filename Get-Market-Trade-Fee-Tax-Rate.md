# GET /market/gettradefeetaxrate

Returns the trade fee tax rate for a purchase on the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/gettradefeetaxrate/`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `billing_address` | string | No | The billing address |
> | `billing_address_two` | string | No | The second billing address line |
> | `billing_country` | string | No | The billing country code |
> | `billing_city` | string | No | The billing city |
> | `billing_state` | string | No | The billing state |
> | `billing_postal_code` | string | No | The billing postal code |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `tradefee_addtax` | boolean | Whether tax is added to the trade fee |
> | `tradefee_taxrate` | number | The trade fee tax rate |

> ### 302 Found
> Redirects to `/market/eligibilitycheck/` when the account is not eligible to purchase.

## Example
```
GET https://steamcommunity.com/market/gettradefeetaxrate/?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&appid=440&billing_country=US
```
`TODO`
