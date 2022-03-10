# GET /inventory/:steamid/:appid/:contextid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/inventory/:steamid/:appid/:contextid`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | `TODO` | `TODO` |
> | `:appid` | `TODO` | `TODO` |
> | `:contextid` | `TODO` | `TODO` |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | `TODO` | Language |
> | `count` | string | `TODO` | `TODO` |
> | `start_assetid` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `assets[]` | array | `TODO` |
> | `assets[].appid` | number | `TODO` |
> | `assets[].contextid` | string | `TODO` |
> | `assets[].assetid` | string | `TODO` |
> | `assets[].classid` | string | `TODO` |
> | `assets[].instanceid` | string | `TODO` |
> | `assets[].amount` | string | `TODO` |
> | `descriptions[]` | array | `TODO` |
> | `descriptions[].appid` | number | `TODO` |
> | `descriptions[].classid` | string | `TODO` |
> | `descriptions[].instanceid` | string | `TODO` |
> | `descriptions[].currency` | number | `TODO` |
> | `descriptions[].background_color` | string | `TODO` |
> | `descriptions[].icon_url` | string | `TODO` |
> | `descriptions[].icon_url_large` | string | `TODO` |
> | `descriptions[].descriptions[]` | array | `TODO` |
> | `descriptions[].descriptions[].value` | string | `TODO` |
> | `descriptions[].descriptions[].color` | string | `TODO` |
> | `descriptions[].tradable` | number | `TODO` |
> | `descriptions[].actions[]` | array | `TODO` |
> | `descriptions[].actions[].link` | string | `TODO` |
> | `descriptions[].actions[].name` | string | `TODO` |
> | `descriptions[].name` | string | `TODO` |
> | `descriptions[].name_color` | string | `TODO` |
> | `descriptions[].type` | string | `TODO` |
> | `descriptions[].market_name` | string | `TODO` |
> | `descriptions[].market_hash_name` | string | `TODO` |
> | `descriptions[].commodity` | number | `TODO` |
> | `descriptions[].market_tradable_restriction` | number | `TODO` |
> | `descriptions[].market_marketable_restriction` | number | `TODO` |
> | `descriptions[].marketable` | number | `TODO` |
> | `descriptions[].tags[]` | array | `TODO` |
> | `descriptions[].tags[].category` | string | `TODO` |
> | `descriptions[].tags[].internal_name` | string | `TODO` |
> | `descriptions[].tags[].localized_category_name` | string | `TODO` |
> | `descriptions[].tags[].localized_tag_name` | string | `TODO` |
> | `descriptions[].tags[].color` | string | `TODO` |
> | `descriptions[].market_actions[]` | array | `TODO` |
> | `descriptions[].market_actions[].link` | string | `TODO` |
> | `descriptions[].market_actions[].name` | string | `TODO` |
> | `total_inventory_count` | number | `TODO` |
> | `success` | number | `TODO` |
> | `rwgrsn` | number | `TODO` |

## Example
```
GET https://steamcommunity.com/inventory/76561198042965266/753/6?l=english&count=1
```
```json
{
    "assets": [
        {
            "appid": 753,
            "contextid": "6",
            "assetid": "18075020609",
            "classid": "667924416",
            "instanceid": "0",
            "amount": "12"
        }
    ],
    "descriptions": [
        {
            "appid": 753,
            "classid": "667924416",
            "instanceid": "0",
            "currency": 0,
            "background_color": "",
            "icon_url": "-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxH5rd9eDAjcFyv45SRYAFMIcKL_PArgVSL403ulRUWEndVKv6gpycBw8gJ10Hsr_3e1Vkg_WcKW5A6YnkxdWIlPHxZL3XxmgJ7pUgiLuQocLlhlPWS9wAxg",
            "icon_url_large": "-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxH5rd9eDAjcFyv45SRYAFMIcKL_PArgVSL403ulRUWEndVKv6gpycBVglIFRRtOPwewYz1qCdcGQb6IrhzdHZwPbwNeKAzj0D65Un0uqQpMLlhlPNIsEiPQ",
            "descriptions": [
                {
                    "value": ""
                }
            ],
            "tradable": 1,
            "owner_actions": [
                {
                    "link": "javascript:PackGameGooIntoBarrel( 753, '%assetid%', 1, 1000, this )",
                    "name": "Pack Gems into a Sack"
                },
                {
                    "link": "javascript:ViewBoosterPackStore()",
                    "name": "Create Booster Pack..."
                }
            ],
            "name": "Gems",
            "type": "Steam Gems",
            "market_name": "Gems",
            "market_hash_name": "753-Gems",
            "market_fee_app": 753,
            "commodity": 1,
            "market_tradable_restriction": 7,
            "market_marketable_restriction": 7,
            "marketable": 0,
            "tags": [
                {
                    "category": "droprate",
                    "internal_name": "droprate_0",
                    "localized_category_name": "Rarity",
                    "localized_tag_name": "Common"
                },
                {
                    "category": "Game",
                    "internal_name": "app_753",
                    "localized_category_name": "Game",
                    "localized_tag_name": "Steam"
                },
                {
                    "category": "Event",
                    "internal_name": "wintersale2014",
                    "localized_category_name": "Event",
                    "localized_tag_name": "Holiday Sale 2014"
                },
                {
                    "category": "item_class",
                    "internal_name": "item_class_7",
                    "localized_category_name": "Item Type",
                    "localized_tag_name": "Gems"
                }
            ]
        }
    ],
    "more_items": 1,
    "last_assetid": "18075020609",
    "total_inventory_count": 201,
    "success": 1,
    "rwgrsn": -2
}
```
