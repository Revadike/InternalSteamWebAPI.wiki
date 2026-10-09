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
> | `:steamid` | number | The 64-bit SteamID of the user |
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `:contextid` | number | The inventory context ID |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `count` | string | Yes | The number of items |
> | `start_assetid` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `assets[]` | array | The items |
> | `assets[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `assets[].contextid` | string | The context ID of the inventory |
> | `assets[].assetid` | string | The asset ID of the item |
> | `assets[].classid` | string | The class ID of the item |
> | `assets[].instanceid` | string | The instance ID of the item |
> | `assets[].amount` | string | The amount |
> | `descriptions[]` | array | The item descriptions |
> | `descriptions[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `descriptions[].classid` | string | The class ID of the item |
> | `descriptions[].instanceid` | string | The instance ID of the item |
> | `descriptions[].currency` | number | The currency code |
> | `descriptions[].background_color` | string | The background color (hex) |
> | `descriptions[].icon_url` | string | URL of the icon |
> | `descriptions[].icon_url_large` | string | URL of the large icon |
> | `descriptions[].descriptions[]` | array | The item descriptions |
> | `descriptions[].descriptions[].value` | string | The value |
> | `descriptions[].descriptions[].color` | string | The color |
> | `descriptions[].tradable` | number | Whether the item is tradable |
> | `descriptions[].actions[]` | array | The item actions |
> | `descriptions[].actions[].link` | string | The URL |
> | `descriptions[].actions[].name` | string | The name |
> | `descriptions[].name` | string | The name |
> | `descriptions[].name_color` | string | The name color |
> | `descriptions[].type` | string | The type |
> | `descriptions[].market_name` | string | The market name of the item |
> | `descriptions[].market_hash_name` | string | The market hash name of the item |
> | `descriptions[].commodity` | number | Whether the item is a commodity |
> | `descriptions[].market_tradable_restriction` | number | The market tradable restriction |
> | `descriptions[].market_marketable_restriction` | number | The market marketable restriction |
> | `descriptions[].marketable` | number | Whether the item is marketable |
> | `descriptions[].tags[]` | array | The tags |
> | `descriptions[].tags[].category` | string | `TODO` |
> | `descriptions[].tags[].internal_name` | string | `TODO` |
> | `descriptions[].tags[].localized_category_name` | string | `TODO` |
> | `descriptions[].tags[].localized_tag_name` | string | `TODO` |
> | `descriptions[].tags[].color` | string | The color |
> | `descriptions[].market_actions[]` | array | The market actions |
> | `descriptions[].market_actions[].link` | string | The URL |
> | `descriptions[].market_actions[].name` | string | The name |
> | `total_inventory_count` | number | `TODO` |
> | `success` | number | Whether the request was successful |
> | `rwgrsn` | number | The revision number (internal) |
> | `more_items` | number | `1` if more items are available |
> | `last_assetid` | string | The asset ID to pass as `start_assetid` to fetch the next page |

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
            "assetid": "21002889211",
            "classid": "8587996888",
            "instanceid": "3172299556",
            "amount": "1"
        }
    ],
    "descriptions": [
        {
            "appid": 753,
            "classid": "8587996888",
            "instanceid": "3172299556",
            "currency": 0,
            "background_color": "",
            "icon_url": "a0b44yVZG6xneuQqGEgxNyzAxlmouy8Ipo0bUlJjRDfF9dQS1eD3AHU-t8xnioHyGdqSZpgsmMIM6FMEdQaUW68-oQRugksFyiuObs_uFveW_Tj4qYkERaSLs-DwgcHlrXUHhJB9aYsUJdLp-eqiACyd1mY",
            "icon_url_large": "a0b44yVZG6xneuQqGEgxNyzAxlmouy8Ipo0bUlJjRDfF9dQS1eD3AHU-t8xnioHyGdqSZpgsmMIM6FMEdQaUW68-oQJhikxRm3jdPJjrT6KT822o89QBQ6PdtOb1jJO2qXFRicR9bI9PLNTp-eqi_CMa0t0",
            "descriptions": [
                {
                    "value": ""
                }
            ],
            "tradable": 0,
            "owner_descriptions": [
                {
                    "value": "Received from completing tasks during an event.",
                    "color": "9C9C9C"
                }
            ],
            "owner_actions": [
                {
                    "link": "javascript:EquipOnSteamProfile()",
                    "name": "Equip on Edit Profile Page"
                }
            ],
            "name": "Steam 3000",
            "type": "Steam 3000 Profile Modifier",
            "market_name": "Steam 3000",
            "market_hash_name": "2021850-Steam 3000",
            "market_fee_app": 2021850,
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
                    "internal_name": "app_2021850",
                    "localized_category_name": "Game",
                    "localized_tag_name": "Steam 3000"
                },
                {
                    "category": "Event",
                    "internal_name": "summersale2022",
                    "localized_category_name": "Event",
                    "localized_tag_name": "Summer Sale 2022"
                },
                {
                    "category": "item_class",
                    "internal_name": "item_class_8",
                    "localized_category_name": "Item Type",
                    "localized_tag_name": "Profile Modifier"
                }
            ],
            "sealed": 0,
            "sealed_type": 0,
            "market_bucket_id": "B2021850-32"
        }
    ],
    "more_items": 1,
    "last_assetid": "21002889211",
    "total_inventory_count": 711,
    "success": 1,
    "rwgrsn": -2
}
```
