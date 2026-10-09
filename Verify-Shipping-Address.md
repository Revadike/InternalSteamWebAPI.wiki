# GET /api/verifyshippingaddress

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/verifyshippingaddress/`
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
> | `correctedAddress` | object | `TODO` |
> | `correctedAddress.address1` | object | `TODO` |
> | `correctedAddress.address1.matches` | boolean | The matches |
> | `correctedAddress.address1.value` | string | The value |
> | `correctedAddress.address2` | object | `TODO` |
> | `correctedAddress.address2.matches` | boolean | The matches |
> | `correctedAddress.address2.value` | string | The value |
> | `correctedAddress.city` | object | `TODO` |
> | `correctedAddress.city.matches` | boolean | The matches |
> | `correctedAddress.city.value` | string | The value |
> | `correctedAddress.state` | object | The state |
> | `correctedAddress.state.matches` | boolean | The matches |
> | `correctedAddress.state.value` | string | The value |
> | `correctedAddress.postcode` | object | `TODO` |
> | `correctedAddress.postcode.matches` | boolean | The matches |
> | `correctedAddress.postcode.value` | string | The value |
> | `verificationDetailExample` | string | `TODO` |
> | `bSuggestedAddressMatches` | boolean | Whether the suggested address matches |
> | `bValidAddress` | boolean | Whether the address is valid |
> | `eShippingAddressVerificationDetail` | number | `TODO` |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message |

## Example
```
GET https://store.steampowered.com/api/verifyshippingaddress/?cc=us&l=english
```
```json
{
    "success": 1,
    "correctedAddress": {
        "address1": {
            "matches": true,
            "value": ""
        },
        "address2": {
            "matches": true,
            "value": ""
        },
        "city": {
            "matches": true,
            "value": ""
        },
        "state": {
            "matches": true,
            "value": ""
        },
        "postcode": {
            "matches": true,
            "value": ""
        }
    },
    "verificationDetailExample": "",
    "bSuggestedAddressMatches": true,
    "bValidAddress": false,
    "eShippingAddressVerificationDetail": 4
}
```