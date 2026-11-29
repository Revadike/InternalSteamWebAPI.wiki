# GET /market/actions (QueryDescription)

Returns the description of an item by market hash name or bucket ID.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | Always `QueryDescription` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[1]` | string | Yes | The market hash name or bucket ID of the item |
> | `[2]` | object | No | The query options |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.classid` | string | The class ID of the item |
> | `data.instanceid` | string | The instance ID of the item |
> | `data.currency` | boolean | Whether the item is a currency |
> | `data.background_color` | string | The background color (hex) |
> | `data.icon_url` | string | URL of the icon |
> | `data.icon_url_large` | string | URL of the large icon |
> | `data.descriptions[]` | array | The item descriptions |
> | `data.descriptions[].type` | string | The description type |
> | `data.descriptions[].value` | string | The description text |
> | `data.descriptions[].name` | string | The description name |
> | `data.descriptions[].color` | string | The description text color (hex) |
> | `data.tradable` | boolean | Whether the item is tradable |
> | `data.actions[]` | array | The item actions |
> | `data.actions[].link` | string | The URL |
> | `data.actions[].name` | string | The name |
> | `data.owner_descriptions[]` | array | The owner descriptions |
> | `data.owner_actions[]` | array | The owner actions |
> | `data.fraudwarnings[]` | array | The fraud warnings |
> | `data.name` | string | The name |
> | `data.name_color` | string | The name color (hex) |
> | `data.type` | string | The type |
> | `data.market_name` | string | The market name of the item |
> | `data.market_hash_name` | string | The market hash name of the item |
> | `data.market_bucket_group_id` | string | The market bucket-group ID, when the item belongs to a group |
> | `data.market_bucket_id` | string | The market bucket ID for this item variant, when available |
> | `data.market_name_inside_group` | string | The variant name within its market bucket group, when available |
> | `data.market_actions[]` | array | The market actions |
> | `data.commodity` | boolean | Whether the item is a commodity |
> | `data.market_tradable_restriction` | number | The market tradable restriction in days |
> | `data.market_marketable_restriction` | number | The market marketable restriction in days |
> | `data.marketable` | boolean | Whether the item is marketable |
> | `data.tags[]` | array | The item tags |
> | `data.tags[].category` | string | The tag category |
> | `data.tags[].internal_name` | string | The internal tag name |
> | `data.tags[].localized_category_name` | string | The localized category name |
> | `data.tags[].localized_tag_name` | string | The localized tag name |
> | `data.tags[].color` | string | The tag color (hex) |
> | `data.sealed` | boolean | Whether the item is sealed |
> | `data.sealed_type` | number | The sealed type |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryDescription&qp=%5B440%2C%22Mann%20Co.%20Supply%20Crate%20Key%22%2Cnull%5D
```
```json
{
    "data": {
        "appid": 440,
        "classid": "101785959",
        "instanceid": "0",
        "currency": false,
        "background_color": "3C352E",
        "icon_url": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEAaR4uURrwvz0N252yVaDVWrRTno9m4ccG2GNqxlQoZrC2aG9hcVGUWflbX_drrVu5UGki5sAij6tOtQ",
        "icon_url_large": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEAaR4uURrwvz0N252yVaDVWrRTno9m4ccG2GNqxlQoZrC2aG9hcVGUWflbX_drrVu5UGki5sAij6tOtQ",
        "descriptions": [
            {
                "type": "text",
                "value": "Used to open locked supply crates.",
                "name": "attribute"
            },
            {
                "type": "text",
                "value": " ",
                "name": "attribute"
            },
            {
                "type": "text",
                "value": "This is a limited use item. Uses: 1",
                "color": "00a000",
                "name": "attribute"
            }
        ],
        "tradable": true,
        "actions": [
            {
                "link": "http://wiki.teamfortress.com/scripts/itemredirect.php?id=5021&lang=en_US",
                "name": "Item Wiki Page..."
            }
        ],
        "owner_descriptions": [],
        "owner_actions": [],
        "fraudwarnings": [],
        "name": "Mann Co. Supply Crate Key",
        "name_color": "7D6D00",
        "type": "Level 5 Tool",
        "market_name": "Mann Co. Supply Crate Key",
        "market_hash_name": "Mann Co. Supply Crate Key",
        "market_actions": [],
        "commodity": true,
        "market_tradable_restriction": 7,
        "market_marketable_restriction": 0,
        "marketable": true,
        "tags": [
            {
                "category": "Quality",
                "internal_name": "Unique",
                "localized_category_name": "Quality",
                "localized_tag_name": "Unique",
                "color": "7D6D00"
            },
            {
                "category": "Type",
                "internal_name": "TF_T",
                "localized_category_name": "Type",
                "localized_tag_name": "Tool"
            }
        ],
        "sealed": false,
        "sealed_type": 0
    }
}
```
