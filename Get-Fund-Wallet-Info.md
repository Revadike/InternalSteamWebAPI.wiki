# GET /api/getfundwalletinfo

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/getfundwalletinfo/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `currency` | string | The currency code |
> | `country_code` | string | The country code |
> | `alternate_min_amount` | boolean | Whether an alternate minimum amount is used |
> | `amounts[]` | array | The amounts |
> | `related_trans_type` | boolean | The related transaction type |
> | `related_trainsid` | boolean | The related transaction ID |
> | `user_wallet` | object | The user's wallet |
> | `user_wallet.amount` | string | The amount |
> | `user_wallet.currency` | string | The currency code |

## Example
```
GET https://store.steampowered.com/api/getfundwalletinfo/?cc=nl&l=english
```
```json
{
    "success": 1,
    "currency": "EUR",
    "country_code": "NL",
    "alternate_min_amount": false,
    "amounts": [
        500,
        1000,
        2500,
        5000,
        10000
    ],
    "related_trans_type": false,
    "related_trainsid": false,
    "user_wallet": {
        "amount": "99999999999",
        "currency": "EUR"
    }
}
```