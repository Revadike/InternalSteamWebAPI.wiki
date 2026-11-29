# GET /market/userbillinginfo

Returns the authenticated user's billing information for the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/userbillinginfo`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `require_billing_info` | boolean | Whether billing information is required |
> | `country_code` | string | The billing country code |
> | `billing_address` | object | The saved billing address, when configured |
> | `billing_address.firstname` | string | The saved first name |
> | `billing_address.lastname` | string | The saved last name |
> | `billing_address.address1` | string | The saved street address |
> | `billing_address.address2` | string | The second address line |
> | `billing_address.city` | string | The saved city |
> | `billing_address.state` | string | The saved state or province |
> | `billing_address.postcode` | string | The saved postal code |
> | `billing_states` | object | The billing states, keyed by `:state` |
> | `billing_states.:state.state_code` | string | The state code |
> | `billing_states.:state.support_shipping` | number | Whether shipping is supported |
> | `billing_states.:state.state_name` | string | The state name |
> | `localized_country` | string | The localized country name |
> | `wallet_info` | object | The wallet information |
> | `wallet_info.wallet_currency` | number | The currency code |
> | `wallet_info.wallet_country` | string | The wallet country code |
> | `wallet_info.wallet_state` | string | The wallet state code |
> | `wallet_info.wallet_fee` | string | The minimum fee |
> | `wallet_info.wallet_fee_minimum` | string | The minimum fee |
> | `wallet_info.wallet_fee_percent` | string | The Steam fee percentage |
> | `wallet_info.wallet_publisher_fee_percent_default` | string | The default publisher fee percentage |
> | `wallet_info.wallet_market_minimum` | string | The minimum market price |
> | `wallet_info.wallet_currency_increment` | string | The currency increment |
> | `wallet_info.wallet_fee_base` | string | The base fee |
> | `wallet_info.wallet_balance` | string | The wallet balance in the minor currency unit |
> | `wallet_info.wallet_delayed_balance` | string | The delayed wallet balance in the minor currency unit |
> | `wallet_info.wallet_max_balance` | string | The maximum wallet balance in the minor currency unit |
> | `wallet_info.wallet_trade_max_balance` | string | The maximum trade wallet balance in the minor currency unit |
> | `wallet_info.success` | number | Whether the wallet information was retrieved |
> | `wallet_info.rwgrsn` | number | The wallet reason code |
> | `account_name` | string | The account name |
> | `ssa` | object | The Steam Subscriber Agreement status |
> | `ssa.last_update` | number | Unix timestamp of the last update |
> | `ssa.latest_accepted` | boolean | Whether the latest agreement was accepted |
> | `ssa.eu_ssa` | boolean | Whether the EU agreement applies |
> | `confirmation_type` | number | The confirmation type |
> | `tax_rate` | object | Tax settings for the market fee |
> | `tax_rate.tradefee_addtax` | boolean or number | Whether tax is added to the market fee |
> | `tax_rate.tradefee_taxrate` | number | The tax rate applied to the market fee, in percent |

## Example
```
GET https://steamcommunity.com/market/userbillinginfo
```
```json
{
    "require_billing_info": true,
    "country_code": "US",
    "billing_states": {
        "Alabama": {
            "state_code": "AL",
            "support_shipping": 1,
            "state_name": "Alabama"
        },
        "Alaska": {
            "state_code": "AK",
            "support_shipping": 1,
            "state_name": "Alaska"
        },
        "American Samoa": {
            "state_code": "AS",
            "support_shipping": 0,
            "state_name": "American Samoa"
        },
        "Arizona": {
            "state_code": "AZ",
            "support_shipping": 1,
            "state_name": "Arizona"
        },
        "Arkansas": {
            "state_code": "AR",
            "support_shipping": 1,
            "state_name": "Arkansas"
        },
        "Armed Forces Americas": {
            "state_code": "AA",
            "support_shipping": 0,
            "state_name": "Armed Forces Americas"
        },
        "Armed Forces Europe": {
            "state_code": "AE",
            "support_shipping": 0,
            "state_name": "Armed Forces Europe"
        },
        "Armed Forces Pacific": {
            "state_code": "AP",
            "support_shipping": 0,
            "state_name": "Armed Forces Pacific"
        },
        "California": {
            "state_code": "CA",
            "support_shipping": 1,
            "state_name": "California"
        },
        "Colorado": {
            "state_code": "CO",
            "support_shipping": 1,
            "state_name": "Colorado"
        },
        "Connecticut": {
            "state_code": "CT",
            "support_shipping": 1,
            "state_name": "Connecticut"
        },
        "Delaware": {
            "state_code": "DE",
            "support_shipping": 1,
            "state_name": "Delaware"
        },
        "District Of Columbia": {
            "state_code": "DC",
            "support_shipping": 1,
            "state_name": "District Of Columbia"
        },
        "Federated States Of Micronesia": {
            "state_code": "FM",
            "support_shipping": 0,
            "state_name": "Federated States Of Micronesia"
        },
        "Florida": {
            "state_code": "FL",
            "support_shipping": 1,
            "state_name": "Florida"
        },
        "Georgia": {
            "state_code": "GA",
            "support_shipping": 1,
            "state_name": "Georgia"
        },
        "Guam": {
            "state_code": "GU",
            "support_shipping": 0,
            "state_name": "Guam"
        },
        "Hawaii": {
            "state_code": "HI",
            "support_shipping": 1,
            "state_name": "Hawaii"
        },
        "Idaho": {
            "state_code": "ID",
            "support_shipping": 1,
            "state_name": "Idaho"
        },
        "Illinois": {
            "state_code": "IL",
            "support_shipping": 1,
            "state_name": "Illinois"
        },
        "Indiana": {
            "state_code": "IN",
            "support_shipping": 1,
            "state_name": "Indiana"
        },
        "Iowa": {
            "state_code": "IA",
            "support_shipping": 1,
            "state_name": "Iowa"
        },
        "Kansas": {
            "state_code": "KS",
            "support_shipping": 1,
            "state_name": "Kansas"
        },
        "Kentucky": {
            "state_code": "KY",
            "support_shipping": 1,
            "state_name": "Kentucky"
        },
        "Louisiana": {
            "state_code": "LA",
            "support_shipping": 1,
            "state_name": "Louisiana"
        },
        "Maine": {
            "state_code": "ME",
            "support_shipping": 1,
            "state_name": "Maine"
        },
        "Marshall Islands": {
            "state_code": "MH",
            "support_shipping": 0,
            "state_name": "Marshall Islands"
        },
        "Maryland": {
            "state_code": "MD",
            "support_shipping": 1,
            "state_name": "Maryland"
        },
        "Massachusetts": {
            "state_code": "MA",
            "support_shipping": 1,
            "state_name": "Massachusetts"
        },
        "Michigan": {
            "state_code": "MI",
            "support_shipping": 1,
            "state_name": "Michigan"
        },
        "Minnesota": {
            "state_code": "MN",
            "support_shipping": 1,
            "state_name": "Minnesota"
        },
        "Mississippi": {
            "state_code": "MS",
            "support_shipping": 1,
            "state_name": "Mississippi"
        },
        "Missouri": {
            "state_code": "MO",
            "support_shipping": 1,
            "state_name": "Missouri"
        },
        "Montana": {
            "state_code": "MT",
            "support_shipping": 1,
            "state_name": "Montana"
        },
        "Nebraska": {
            "state_code": "NE",
            "support_shipping": 1,
            "state_name": "Nebraska"
        },
        "Nevada": {
            "state_code": "NV",
            "support_shipping": 1,
            "state_name": "Nevada"
        },
        "New Hampshire": {
            "state_code": "NH",
            "support_shipping": 1,
            "state_name": "New Hampshire"
        },
        "New Jersey": {
            "state_code": "NJ",
            "support_shipping": 1,
            "state_name": "New Jersey"
        },
        "New Mexico": {
            "state_code": "NM",
            "support_shipping": 1,
            "state_name": "New Mexico"
        },
        "New York": {
            "state_code": "NY",
            "support_shipping": 1,
            "state_name": "New York"
        },
        "North Carolina": {
            "state_code": "NC",
            "support_shipping": 1,
            "state_name": "North Carolina"
        },
        "North Dakota": {
            "state_code": "ND",
            "support_shipping": 1,
            "state_name": "North Dakota"
        },
        "Northern Mariana Islands": {
            "state_code": "MP",
            "support_shipping": 0,
            "state_name": "Northern Mariana Islands"
        },
        "Ohio": {
            "state_code": "OH",
            "support_shipping": 1,
            "state_name": "Ohio"
        },
        "Oklahoma": {
            "state_code": "OK",
            "support_shipping": 1,
            "state_name": "Oklahoma"
        },
        "Oregon": {
            "state_code": "OR",
            "support_shipping": 1,
            "state_name": "Oregon"
        },
        "Palau": {
            "state_code": "PW",
            "support_shipping": 0,
            "state_name": "Palau"
        },
        "Pennsylvania": {
            "state_code": "PA",
            "support_shipping": 1,
            "state_name": "Pennsylvania"
        },
        "Puerto Rico": {
            "state_code": "PR",
            "support_shipping": 0,
            "state_name": "Puerto Rico"
        },
        "Rhode Island": {
            "state_code": "RI",
            "support_shipping": 1,
            "state_name": "Rhode Island"
        },
        "South Carolina": {
            "state_code": "SC",
            "support_shipping": 1,
            "state_name": "South Carolina"
        },
        "South Dakota": {
            "state_code": "SD",
            "support_shipping": 1,
            "state_name": "South Dakota"
        },
        "Tennessee": {
            "state_code": "TN",
            "support_shipping": 1,
            "state_name": "Tennessee"
        },
        "Texas": {
            "state_code": "TX",
            "support_shipping": 1,
            "state_name": "Texas"
        },
        "Utah": {
            "state_code": "UT",
            "support_shipping": 1,
            "state_name": "Utah"
        },
        "Vermont": {
            "state_code": "VT",
            "support_shipping": 1,
            "state_name": "Vermont"
        },
        "Virgin Islands": {
            "state_code": "VI",
            "support_shipping": 0,
            "state_name": "Virgin Islands"
        },
        "Virginia": {
            "state_code": "VA",
            "support_shipping": 1,
            "state_name": "Virginia"
        },
        "Washington": {
            "state_code": "WA",
            "support_shipping": 1,
            "state_name": "Washington"
        },
        "West Virginia": {
            "state_code": "WV",
            "support_shipping": 1,
            "state_name": "West Virginia"
        },
        "Wisconsin": {
            "state_code": "WI",
            "support_shipping": 1,
            "state_name": "Wisconsin"
        },
        "Wyoming": {
            "state_code": "WY",
            "support_shipping": 1,
            "state_name": "Wyoming"
        }
    },
    "localized_country": "United States",
    "wallet_info": {
        "wallet_currency": 1,
        "wallet_country": "US",
        "wallet_state": "WA",
        "wallet_fee": "1",
        "wallet_fee_minimum": "1",
        "wallet_fee_percent": "0.05",
        "wallet_publisher_fee_percent_default": "0.10",
        "wallet_market_minimum": "1",
        "wallet_currency_increment": "1",
        "wallet_fee_base": "0",
        "wallet_balance": "0",
        "wallet_delayed_balance": "0",
        "wallet_max_balance": "200000",
        "wallet_trade_max_balance": "180000",
        "success": 1,
        "rwgrsn": -2
    },
    "account_name": "steamkeytrade",
    "ssa": {
        "last_update": 1727397275,
        "latest_accepted": true,
        "eu_ssa": false
    },
    "confirmation_type": 0
}
```
