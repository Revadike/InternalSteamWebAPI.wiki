# GET /market/recent

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/recent`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `country ` | string | YES | The country  |
> | `language` | string |   YES  | The language in which the response will be displayed |
> | `currency` | string |   YES  | The currency in which the response will be displayed |
> | `norender` | string | NO | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `more` | boolean | Whether there are more results |
> | `results_html` | boolean | HTML of the results |
> | `listinginfo` | object | The listing information |
> | `listinginfo.:listingid` | object | The listing information |
> | `listinginfo.:listingid.listingid` | string | The listing ID |
> | `listinginfo.:listingid.price` | number | The price |
> | `listinginfo.:listingid.fee` | number | The fee |
> | `listinginfo.:listingid.publisher_fee_app` | number | The publisher fee app ID |
> | `listinginfo.:listingid.publisher_fee_percent` | string | The publisher fee percentage |
> | `listinginfo.:listingid.currencyid` | number | The currency ID |
> | `listinginfo.:listingid.steam_fee` | number | The Steam fee |
> | `listinginfo.:listingid.publisher_fee` | number | The publisher fee |
> | `listinginfo.:listingid.converted_price` | number | The converted price |
> | `listinginfo.:listingid.converted_fee` | number | The converted fee |
> | `listinginfo.:listingid.converted_currencyid` | number | The converted currency ID |
> | `listinginfo.:listingid.converted_steam_fee` | number | The converted Steam fee |
> | `listinginfo.:listingid.converted_publisher_fee` | number | The converted publisher fee |
> | `listinginfo.:listingid.converted_price_per_unit` | number | The converted price per unit |
> | `listinginfo.:listingid.converted_fee_per_unit` | number | The converted fee per unit |
> | `listinginfo.:listingid.converted_steam_fee_per_unit` | number | The converted Steam fee per unit |
> | `listinginfo.:listingid.converted_publisher_fee_per_unit` | number | The converted publisher fee per unit |
> | `listinginfo.:listingid.asset` | object | The asset |
> | `listinginfo.:listingid.asset.currency` | number | The currency code |
> | `listinginfo.:listingid.asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `listinginfo.:listingid.asset.contextid` | string | The context ID of the inventory |
> | `listinginfo.:listingid.asset.id` | string | The unique identifier |
> | `listinginfo.:listingid.asset.amount` | string | The amount |
> | `listinginfo.:listingid.asset.market_actions[]` | array | The market actions |
> | `listinginfo.:listingid.asset.market_actions[].link` | string | The URL |
> | `listinginfo.:listingid.asset.market_actions[].name` | string | The name |
> | `purchaseinfo[]` | array | The purchase information |
> | `assets` | object | The items |
> | `assets.:appid` | object | The items |
> | `assets.:appid.:contextid` | object | The items |
> | `assets.:appid.:contextid.:assetid` | object | The items |
> | `assets.:appid.:contextid.:assetid.currency` | number | The currency code |
> | `assets.:appid.:contextid.:assetid.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `assets.:appid.:contextid.:assetid.contextid` | string | The context ID of the inventory |
> | `assets.:appid.:contextid.:assetid.id` | string | The unique identifier |
> | `assets.:appid.:contextid.:assetid.classid` | string | The class ID of the item |
> | `assets.:appid.:contextid.:assetid.instanceid` | string | The instance ID of the item |
> | `assets.:appid.:contextid.:assetid.amount` | string | The amount |
> | `assets.:appid.:contextid.:assetid.status` | number | The status code |
> | `assets.:appid.:contextid.:assetid.original_amount` | string | The original amount |
> | `assets.:appid.:contextid.:assetid.unowned_id` | string | The unowned ID |
> | `assets.:appid.:contextid.:assetid.unowned_contextid` | string | The unowned context ID |
> | `assets.:appid.:contextid.:assetid.background_color` | string | The background color (hex) |
> | `assets.:appid.:contextid.:assetid.icon_url` | string | URL of the icon |
> | `assets.:appid.:contextid.:assetid.icon_url_large` | string | URL of the large icon |
> | `assets.:appid.:contextid.:assetid.descriptions[]` | array | The item descriptions |
> | `assets.:appid.:contextid.:assetid.descriptions[].value` | string | The value |
> | `assets.:appid.:contextid.:assetid.descriptions[].color` | string | The color |
> | `assets.:appid.:contextid.:assetid.tradable` | number | Whether the item is tradable |
> | `assets.:appid.:contextid.:assetid.actions[]` | array | The item actions |
> | `assets.:appid.:contextid.:assetid.actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name_color` | string | The name color |
> | `assets.:appid.:contextid.:assetid.type` | string | The type |
> | `assets.:appid.:contextid.:assetid.market_name` | string | The market name of the item |
> | `assets.:appid.:contextid.:assetid.market_hash_name` | string | The market hash name of the item |
> | `assets.:appid.:contextid.:assetid.commodity` | number | Whether the item is a commodity |
> | `assets.:appid.:contextid.:assetid.market_tradable_restriction` | number | The market tradable restriction |
> | `assets.:appid.:contextid.:assetid.market_marketable_restriction` | number | The market marketable restriction |
> | `assets.:appid.:contextid.:assetid.marketable` | number | Whether the item is marketable |
> | `assets.:appid.:contextid.:assetid.app_icon` | string | URL of the app icon |
> | `assets.:appid.:contextid.:assetid.owner` | number | The 64-bit SteamID of the item owner |
> | `assets.:appid.:contextid.:assetid.descriptions[].type` | string | The type |
> | `assets.:appid.:contextid.:assetid.market_actions[]` | array | The market actions |
> | `assets.:appid.:contextid.:assetid.market_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.market_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.owner_actions[]` | array | The owner actions |
> | `assets.:appid.:contextid.:assetid.owner_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.owner_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.market_fee_app` | number | The market fee app ID |
> | `assets.:appid.:contextid.:assetid.item_expiration` | string | The item expiration date |
> | `currency[]` | array | The currency code |
> | `hovers` | boolean | `TODO` |
> | `app_data` | object | The app data, keyed by AppID |
> | `app_data.:id` | object | The app data, keyed by AppID |
> | `app_data.:id.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `app_data.:id.name` | string | The name |
> | `app_data.:id.icon` | string | URL of the icon |
> | `app_data.:id.link` | string | The URL |
> | `last_time` | number | `TODO` |
> | `last_listing` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/market/recent?country=NL&language=english&currency=3&norender=1
```
```json
{
    "success": true,
    "more": false,
    "results_html": false,
    "listinginfo": {
        "522011779440972072": {
            "listingid": "522011779440972072",
            "price": 2047,
            "fee": 306,
            "publisher_fee_app": 440,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2020,
            "steam_fee": 102,
            "publisher_fee": 204,
            "converted_price": 1283,
            "converted_fee": 192,
            "converted_currencyid": 2003,
            "converted_steam_fee": 64,
            "converted_publisher_fee": 128,
            "converted_price_per_unit": 1283,
            "converted_fee_per_unit": 192,
            "converted_steam_fee_per_unit": 64,
            "converted_publisher_fee_per_unit": 128,
            "asset": {
                "currency": 0,
                "appid": 440,
                "contextid": "2",
                "id": "17654508675",
                "amount": "1"
            }
        },
        "551285176970252572": {
            "listingid": "551285176970252572",
            "price": 1,
            "fee": 2,
            "publisher_fee_app": 218620,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2001,
            "steam_fee": 1,
            "publisher_fee": 1,
            "converted_price": 1,
            "converted_fee": 2,
            "converted_currencyid": 2003,
            "converted_steam_fee": 1,
            "converted_publisher_fee": 1,
            "converted_price_per_unit": 1,
            "converted_fee_per_unit": 2,
            "converted_steam_fee_per_unit": 1,
            "converted_publisher_fee_per_unit": 1,
            "asset": {
                "currency": 0,
                "appid": 218620,
                "contextid": "2",
                "id": "702131030711186346",
                "amount": "1"
            }
        },
        "534396678414237853": {
            "listingid": "534396678414237853",
            "price": 300,
            "fee": 170,
            "publisher_fee_app": 375010,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "steam_fee": 85,
            "publisher_fee": 85,
            "converted_price": 4,
            "converted_fee": 2,
            "converted_currencyid": 2003,
            "converted_steam_fee": 1,
            "converted_publisher_fee": 1,
            "converted_price_per_unit": 4,
            "converted_fee_per_unit": 2,
            "converted_steam_fee_per_unit": 1,
            "converted_publisher_fee_per_unit": 1,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "39541035048",
                "amount": "1"
            }
        },
        "541152077826679149": {
            "listingid": "541152077826679149",
            "price": 800,
            "fee": 120,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2001,
            "steam_fee": 40,
            "publisher_fee": 80,
            "converted_price": 716,
            "converted_fee": 106,
            "converted_currencyid": 2003,
            "converted_steam_fee": 35,
            "converted_publisher_fee": 71,
            "converted_price_per_unit": 716,
            "converted_fee_per_unit": 106,
            "converted_steam_fee_per_unit": 35,
            "converted_publisher_fee_per_unit": 71,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "53924804236",
                "amount": "1",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        },
        "544529777546735114": {
            "listingid": "544529777546735114",
            "price": 0,
            "fee": 0,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "48866898553",
                "amount": "0",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        },
        "552411076968696570": {
            "listingid": "552411076968696570",
            "price": 250,
            "fee": 37,
            "publisher_fee_app": 252490,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2001,
            "steam_fee": 12,
            "publisher_fee": 25,
            "converted_price": 224,
            "converted_fee": 33,
            "converted_currencyid": 2003,
            "converted_steam_fee": 11,
            "converted_publisher_fee": 22,
            "converted_price_per_unit": 224,
            "converted_fee_per_unit": 33,
            "converted_steam_fee_per_unit": 11,
            "converted_publisher_fee_per_unit": 22,
            "asset": {
                "currency": 0,
                "appid": 252490,
                "contextid": "2",
                "id": "514130475692171870",
                "amount": "1"
            }
        },
        "534396678414247249": {
            "listingid": "534396678414247249",
            "price": 231,
            "fee": 34,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2001,
            "steam_fee": 11,
            "publisher_fee": 23,
            "converted_price": 207,
            "converted_fee": 30,
            "converted_currencyid": 2003,
            "converted_steam_fee": 10,
            "converted_publisher_fee": 20,
            "converted_price_per_unit": 207,
            "converted_fee_per_unit": 30,
            "converted_steam_fee_per_unit": 10,
            "converted_publisher_fee_per_unit": 20,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "54016318409",
                "amount": "1",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%2020302038822A0020082310296821702048205028A82167712D9DB4",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        },
        "544529777546751782": {
            "listingid": "544529777546751782",
            "price": 36522,
            "fee": 5478,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "steam_fee": 1826,
            "publisher_fee": 3652,
            "converted_price": 384,
            "converted_fee": 57,
            "converted_currencyid": 2003,
            "converted_steam_fee": 19,
            "converted_publisher_fee": 38,
            "converted_price_per_unit": 384,
            "converted_fee_per_unit": 57,
            "converted_steam_fee_per_unit": 19,
            "converted_publisher_fee_per_unit": 38,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "49128311804",
                "amount": "1",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        },
        "544529777546738930": {
            "listingid": "544529777546738930",
            "price": 8697,
            "fee": 1303,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "steam_fee": 434,
            "publisher_fee": 869,
            "converted_price": 92,
            "converted_fee": 13,
            "converted_currencyid": 2003,
            "converted_steam_fee": 4,
            "converted_publisher_fee": 9,
            "converted_price_per_unit": 92,
            "converted_fee_per_unit": 13,
            "converted_steam_fee_per_unit": 4,
            "converted_publisher_fee_per_unit": 9,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "48866870546",
                "amount": "1",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        },
        "544529777546726258": {
            "listingid": "544529777546726258",
            "price": 4349,
            "fee": 651,
            "publisher_fee_app": 730,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "steam_fee": 217,
            "publisher_fee": 434,
            "converted_price": 46,
            "converted_fee": 6,
            "converted_currencyid": 2003,
            "converted_steam_fee": 2,
            "converted_publisher_fee": 4,
            "converted_price_per_unit": 46,
            "converted_fee_per_unit": 6,
            "converted_steam_fee_per_unit": 2,
            "converted_publisher_fee_per_unit": 4,
            "asset": {
                "currency": 0,
                "appid": 730,
                "contextid": "2",
                "id": "50507038312",
                "amount": "1",
                "market_actions": [
                    {
                        "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                        "name": "Inspect in Game..."
                    }
                ]
            }
        }
    },
    "purchaseinfo": [],
    "assets": {
        "440": {
            "2": {
                "17654508675": {
                    "currency": 0,
                    "appid": 440,
                    "contextid": "2",
                    "id": "17654508675",
                    "classid": "9009375853",
                    "instanceid": "8982873397",
                    "amount": "1",
                    "status": 2,
                    "original_amount": "1",
                    "unowned_id": "17654508675",
                    "unowned_contextid": "2",
                    "background_color": "3C352E",
                    "icon_url": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEMaQkUTxr2vTx8mMnvA-aHAfQ_ktk664Ma2gl7mAJwMfeKNjJ0Zg3UBO5aBKc78FnvWXJi7sEzUITjo-oCLw68vNDCO7gqZN1IS8XRW6TTNF2v9Atm15nBp683",
                    "icon_url_large": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEMaQkUTxr2vTx8mMnvA-aHAfQ_ktk664Ma2gl7mAJwMfeKNjJ0Zg3UBO5aBKc78FnvWXJi7sEzUITjo-oCLw68vNDCO7gqZN1IS8XRW6TTNF2v9Atm15nBp683",
                    "descriptions": [
                        {
                            "value": "Festivized",
                            "color": "ffd700",
                            "name": "attribute"
                        },
                        {
                            "value": "Killstreaker: Incinerator",
                            "color": "7ea9d1",
                            "name": "attribute"
                        },
                        {
                            "value": "Sheen: Villainous Violet",
                            "color": "7ea9d1",
                            "name": "attribute"
                        },
                        {
                            "value": "Killstreaks Active",
                            "color": "7ea9d1",
                            "name": "attribute"
                        },
                        {
                            "type": "usertext",
                            "value": "''if you couldn't tell, its a picture of my butt''",
                            "name": "attribute"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "http://wiki.teamfortress.com/scripts/itemredirect.php?id=474&lang=en_US",
                            "name": "Item Wiki Page..."
                        }
                    ],
                    "fraudwarnings": [
                        "This item has been renamed.\nOriginal name: \"Conscientious Objector\""
                    ],
                    "name": "''eat this !!!''",
                    "name_color": "7D6D00",
                    "type": "Level 25 Sign",
                    "market_name": "Festivized Professional Killstreak Conscientious Objector",
                    "market_hash_name": "Festivized Professional Killstreak Conscientious Objector",
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 0,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg",
                    "owner": 0
                }
            }
        },
        "730": {
            "2": {
                "53924804236": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "53924804236",
                    "classid": "7993038731",
                    "instanceid": "302028390",
                    "amount": "1",
                    "status": 10,
                    "original_amount": "1",
                    "unowned_id": "53924804236",
                    "unowned_contextid": "16",
                    "background_color": "3d293f",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wipC6s2vY_A6H_6cG3GVwPtJveRtRjy-20905WnVn9z8dX6RaQAmA5p2QuAI5xnpw4HuZuzjtgzd2olEzHr6iiNXrnE8FSMYuTI",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "Exterior: Field-Tested",
                            "name": "exterior_wear"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "Powerful and reliable, the AK-47 is one of the most popular assault rifles in the world. It is most deadly in short, controlled bursts of fire. It has been custom painted with a wine and white-colored base and finished with gold accents.\n\n<i>\"Don't look at it that way—it's an art piece, not a tool for violence\"</i>",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "The Radiant Collection",
                            "color": "9da1a9",
                            "name": "itemset_name"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "AK-47 | Nouveau Rouge",
                    "name_color": "d32ce6",
                    "type": "Classified Rifle",
                    "market_name": "AK-47 | Nouveau Rouge (Field-Tested)",
                    "market_hash_name": "AK-47 | Nouveau Rouge (Field-Tested)",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "AK-47 | Nouveau Rouge",
                    "market_bucket_group_id": "G1807209D0A3004",
                    "sealed_type": 0,
                    "market_name_inside_group": "Field-Tested",
                    "market_bucket_id": "1807209D0A300438A4E1F5F503",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                },
                "48866898553": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "48866898553",
                    "classid": "7993037217",
                    "instanceid": "8038478010",
                    "amount": "0",
                    "status": 4,
                    "original_amount": "1",
                    "unowned_id": "48866898553",
                    "unowned_contextid": "16",
                    "background_color": "342c42",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwiYbf-jFk7uW-V7RlL_KcHVidxOp_pewnSizlk0Ry5D-Dzt2udiiVblV1DpVxRe4Ithm4xNO0Mrnh4lff2YlFyDK-0H1iaqxu3g",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "Exterior: Field-Tested",
                            "name": "exterior_wear"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "High risk and high reward, the infamous AWP is recognizable by its signature report and one-shot, one-kill policy. It is constructed of metal panels and durable electronic components.\n\n<i>Build a better world</i>",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "The Gamma Collection",
                            "color": "9da1a9",
                            "name": "itemset_name"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "<br><div id=\"sticker_info\" class=\"sticker_info\" style=\"border: 2px solid rgb(102, 102, 102); border-radius: 6px; width=100%; margin:4px; padding:8px;\"><center><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/flux_glitter.60bf263d95f2085a0f7a10923d0c2751c7c0ba75.png\" title=\"Sticker: Fluxo (Glitter) | Paris 2023\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/furi.06e57052c7cbac73ee845c73a3e9f1b97779fd5f.png\" title=\"Sticker: FURIA | 2020 RMR\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/flux.ddb6e1160acaa461acfb442278360f851997c4d0.png\" title=\"Sticker: Fluxo | Paris 2023\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/navi.4c0effcab876ed952edb72916aa42e5fd16c1fbd.png\" title=\"Sticker: Natus Vincere | 2020 RMR\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/flux_glitter.60bf263d95f2085a0f7a10923d0c2751c7c0ba75.png\" title=\"Sticker: Fluxo (Glitter) | Paris 2023\"><br>Sticker: Fluxo (Glitter) | Paris 2023, FURIA | 2020 RMR, Fluxo | Paris 2023, Natus Vincere | 2020 RMR, Fluxo (Glitter) | Paris 2023</center></div>",
                            "name": "sticker_info"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "AWP | Phobos",
                    "name_color": "8847ff",
                    "type": "Restricted Sniper Rifle",
                    "market_name": "AWP | Phobos (Field-Tested)",
                    "market_hash_name": "AWP | Phobos (Field-Tested)",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "AWP | Phobos",
                    "market_bucket_group_id": "G180920C8043004",
                    "sealed_type": 0,
                    "market_name_inside_group": "Field-Tested",
                    "market_bucket_id": "180920C804300438A4E1F5F503",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                },
                "54016318409": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "54016318409",
                    "classid": "5721066240",
                    "instanceid": "9063150977",
                    "amount": "1",
                    "status": 10,
                    "original_amount": "1",
                    "unowned_id": "54016318409",
                    "unowned_contextid": "16",
                    "background_color": "2d3042",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIijyEKzb_3d19nuMWmO4VN7y9elpF--RE71mJTjqSAJ6_GqavE1cfPAWT7EkLkvtLk-FivmzUki4zjWyIy3MSXA6R3KQQo",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "This item features StatTrak™ technology, which tracks certain statistics when equipped by its owner.",
                            "color": "99ccff",
                            "name": "stattrak_type"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "This item tracks Official Competitive MVPs.",
                            "color": "CF6A32",
                            "name": "stattrak_score"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "This Music Kit will replace all of the music in the game and is shareable with anyone you are playing with. It also includes an MVP Anthem that plays for everyone in the match when you are MVP.\n\nThe Music Kit replaces the following music:\n- Main Menu\n- Round Start and End\n- Map Objective\n- Ten Second Warning\n- Death Camera",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "What else needs to be said? Feel The Power. Lock in with this high-energy electro Music Kit from DRYDEN.",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%2020302038822A0020082310296821702048205028A82167712D9DB4",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "StatTrak™ Music Kit | DRYDEN, Feel The Power",
                    "name_color": "4b69ff",
                    "type": "StatTrak™ High Grade Music Kit",
                    "market_name": "StatTrak™ Music Kit | DRYDEN, Feel The Power",
                    "market_hash_name": "StatTrak™ Music Kit | DRYDEN, Feel The Power",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%2020302038822A0020082310296821702048205028A82167712D9DB4",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "Music Kit | DRYDEN, Feel The Power",
                    "market_bucket_group_id": "G18A20A3004880147",
                    "sealed_type": 0,
                    "market_name_inside_group": "StatTrak™",
                    "market_bucket_id": "18A20A300948015000880147",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                },
                "49128311804": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "49128311804",
                    "classid": "7993035953",
                    "instanceid": "6276344847",
                    "amount": "1",
                    "status": 10,
                    "original_amount": "1",
                    "unowned_id": "49128311804",
                    "unowned_contextid": "16",
                    "background_color": "3d293f",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wiFO0POlPPNSI_-UGm-Zz-llj-xsSyCmmFMi5GrcwtivdnnCOgd2DsNxTeIJuxbqk9XuN-_i5gKI3d1BxH35iy1P8G81tKMOXOY4",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "Exterior: Field-Tested",
                            "name": "exterior_wear"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "Powerful and reliable, the AK-47 is one of the most popular assault rifles in the world. It is most deadly in short, controlled bursts of fire. It has been custom painted with a vibrant green and blue gradient.\n\n<i>Cold to the touch</i>",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "The Recoil Collection",
                            "color": "9da1a9",
                            "name": "itemset_name"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "<br><div id=\"sticker_info\" class=\"sticker_info\" style=\"border: 2px solid rgb(102, 102, 102); border-radius: 6px; width=100; margin:4px; padding:8px;\"><center><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/god.60adf23f25b9cfb8de1c23911c603a1704a40ec5.png\" title=\"Sticker: GODSENT | 2020 RMR\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/god.60adf23f25b9cfb8de1c23911c603a1704a40ec5.png\" title=\"Sticker: GODSENT | 2020 RMR\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/god.60adf23f25b9cfb8de1c23911c603a1704a40ec5.png\" title=\"Sticker: GODSENT | 2020 RMR\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/god.60adf23f25b9cfb8de1c23911c603a1704a40ec5.png\" title=\"Sticker: GODSENT | 2020 RMR\"><br>Sticker: GODSENT | 2020 RMR, GODSENT | 2020 RMR, GODSENT | 2020 RMR, GODSENT | 2020 RMR</center></div>",
                            "name": "sticker_info"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "AK-47 | Ice Coaled",
                    "name_color": "d32ce6",
                    "type": "Classified Rifle",
                    "market_name": "AK-47 | Ice Coaled (Field-Tested)",
                    "market_hash_name": "AK-47 | Ice Coaled (Field-Tested)",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "AK-47 | Ice Coaled",
                    "market_bucket_group_id": "G180720F7083004",
                    "sealed_type": 0,
                    "market_name_inside_group": "Field-Tested",
                    "market_bucket_id": "180720F708300438A4E1F5F503",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                },
                "48866870546": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "48866870546",
                    "classid": "7993037912",
                    "instanceid": "8038478011",
                    "amount": "1",
                    "status": 10,
                    "original_amount": "1",
                    "unowned_id": "48866870546",
                    "unowned_contextid": "16",
                    "background_color": "342c42",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL1m5fn8Sdk6OGRbKFsJ_yWMWKIztF7teVgWiT9l0kk62TSztz_J37BOwUiApV2FLNfsRmxk4W2Nujm4VTYi4JEyy6qiTQJsHg2Prd1sg",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "Exterior: Field-Tested",
                            "name": "exterior_wear"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "As expensive as it is powerful, the Desert Eagle is an iconic pistol that is difficult to master but surprisingly accurate at long range. Its custom paint job creates an optical illusion and appears to change the weapon's geometry.\n\n<i>Required power supply sold separately</i>",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "The Prisma Collection",
                            "color": "9da1a9",
                            "name": "itemset_name"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "<br><div id=\"sticker_info\" class=\"sticker_info\" style=\"border: 2px solid rgb(102, 102, 102); border-radius: 6px; width=100%; margin:4px; padding:8px;\"><center><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/nein.0ae6da219ac28c5d4b345b2a7b2cc0bcb6043a55.png\" title=\"Sticker: 9INE | Paris 2023\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/gray.fd8ba2a886192a30011cd5f95b09aa5a6832ae7d.png\" title=\"Sticker: Grayhound Gaming | Paris 2023\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/paris2023/navi.4395f0118de60d641841367a08ff82282936badd.png\" title=\"Sticker: Natus Vincere | Paris 2023\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/rmr2020/nip_holo.32216d4544a35b60f914c40cef7a19acd71b0aa7.png\" title=\"Sticker: Ninjas in Pyjamas (Holo) | 2020 RMR\"><br>Sticker: 9INE | Paris 2023, Grayhound Gaming | Paris 2023, Natus Vincere | Paris 2023, Ninjas in Pyjamas (Holo) | 2020 RMR</center></div>",
                            "name": "sticker_info"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "Desert Eagle | Light Rail",
                    "name_color": "8847ff",
                    "type": "Restricted Pistol",
                    "market_name": "Desert Eagle | Light Rail (Field-Tested)",
                    "market_hash_name": "Desert Eagle | Light Rail (Field-Tested)",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "Desert Eagle | Light Rail",
                    "market_bucket_group_id": "G180120C9063004",
                    "sealed_type": 0,
                    "market_name_inside_group": "Field-Tested",
                    "market_bucket_id": "180120C906300438A4E1F5F503",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                },
                "50507038312": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "50507038312",
                    "classid": "7993037841",
                    "instanceid": "8242236640",
                    "amount": "1",
                    "status": 10,
                    "original_amount": "1",
                    "unowned_id": "50507038312",
                    "unowned_contextid": "16",
                    "background_color": "2d3042",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL1m5fn8Sdk7uORbKFsJ_yWMWSf0-d4pOlgTieMmBgjuiiI1NiuJX7Cbw9xXJshR-RY5hO5wNTgNuzn4A3Y2NkXxCv_jHka7y5usOocEf1ykShuajs",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "Exterior: Field-Tested",
                            "name": "exterior_wear"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "As expensive as it is powerful, the Desert Eagle is an iconic pistol that is difficult to master but surprisingly accurate at long range. It has been laser-etched and given a custom leather grip.\n\n<i>Protect. Hope. Trust. Persevere.</i>",
                            "name": "description"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "The Revolver Case Collection",
                            "color": "9da1a9",
                            "name": "itemset_name"
                        },
                        {
                            "type": "html",
                            "value": " ",
                            "name": "blank"
                        },
                        {
                            "type": "html",
                            "value": "<br><div id=\"sticker_info\" class=\"sticker_info\" style=\"border: 2px solid rgb(102, 102, 102); border-radius: 6px; width=100%; margin:4px; padding:8px;\"><center><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/community02/just_trolling.aea898c68a9780230a3da230985eeec6b74b096c.png\" title=\"Sticker: Just Trolling\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/bud2025/navi.2cba2cf8cdbac08bedafdb6483298d4585052a2d.png\" title=\"Sticker: Natus Vincere | Budapest 2025\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/community02/flickshot.8ada359e195b3084a95d413018b5fc3300a6775d.png\" title=\"Sticker: Flickshot\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/community02/hohoho.3cafbaafa3f48cc91ab0f81e579cb2bfeb581bfa.png\" title=\"Sticker: Ho Ho Ho\"><img width=64 height=48 src=\"https://cdn.steamstatic.com/apps/730/icons/econ/stickers/community02/workforfood.225a2b1378cc5e0461dd30dab356185f2313a5e6.png\" title=\"Sticker: Work For Ammo\"><br>Sticker: Just Trolling, Natus Vincere | Budapest 2025, Flickshot, Ho Ho Ho, Work For Ammo</center></div>",
                            "name": "sticker_info"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "Desert Eagle | Corinthian",
                    "name_color": "4b69ff",
                    "type": "Mil-Spec Grade Pistol",
                    "market_name": "Desert Eagle | Corinthian (Field-Tested)",
                    "market_hash_name": "Desert Eagle | Corinthian (Field-Tested)",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20%propid:6%",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 0,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "Desert Eagle | Corinthian",
                    "market_bucket_group_id": "G180120FD033004",
                    "sealed_type": 0,
                    "market_name_inside_group": "Field-Tested",
                    "market_bucket_id": "180120FD03300438A4E1F5F503",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                }
            }
        },
        "753": {
            "6": {
                "39541035048": {
                    "currency": 0,
                    "appid": 753,
                    "contextid": "6",
                    "id": "39541035048",
                    "classid": "1010377005",
                    "instanceid": "0",
                    "amount": "1",
                    "status": 2,
                    "original_amount": "1",
                    "unowned_id": "39927288371",
                    "unowned_contextid": "6",
                    "background_color": "",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NoIwXMNmChCIzb02CledeRvPYDV1Qzv5-uAHXPyNWfHfHOIGlxqSbtWZjzd-Tug7OTBEDDIQO4rEA0CeqVS8zBBOpraOhcjlNlc7We3hUB4DCkhf8RBdVK9y3VGZr92zHJFdZ5Tm3HyI8XcjVtlPkBrWO61B-6QPoL3lCp1W09gAeBEM53TtSc_He-j9A",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NoIwXMNmChCIzb02CledeRvPYDV1Qzv5-uAHXPyNWfHfHOIGlxqSbtWZjzd-Tug7OTBEDDIQO4rEA0CeqVS8zBBOpraOhcjlNlc7We3hUB4DCkhf8RBdVK9y3VGZr92zHJFdZ5Tm3HyI8XcjVtlPkBrWO61B-6QPoL3lCp1W09gAeBEM53TtSc_He-j9A",
                    "descriptions": [
                        {
                            "value": "Art by Martin Sobr"
                        }
                    ],
                    "tradable": 1,
                    "owner_actions": [
                        {
                            "link": "https://steamcommunity.com/my/gamecards/375010/",
                            "name": "View badge progress"
                        },
                        {
                            "link": "javascript:GetGooValue( '%contextid%', '%assetid%', 375010, 6, 0 )",
                            "name": "Turn into Gems..."
                        }
                    ],
                    "name": "Space suit",
                    "type": "Energy Balance Trading Card",
                    "market_name": "Space suit",
                    "market_hash_name": "375010-Space suit",
                    "market_fee_app": 375010,
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "market_bucket_id": "B375010-6",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg",
                    "owner": 0
                }
            }
        },
        "218620": {
            "2": {
                "702131030711186346": {
                    "currency": 0,
                    "appid": 218620,
                    "contextid": "2",
                    "id": "702131030711186346",
                    "classid": "1972476124",
                    "instanceid": "0",
                    "amount": "1",
                    "status": 2,
                    "original_amount": "1",
                    "unowned_id": "492738377464297668",
                    "unowned_contextid": "2",
                    "background_color": "",
                    "icon_url": "Zdz9M__DRyWWgV4v0jFnggjSkxovIQ9CTRks-oaa8c6n-7f-xFJOFPXgbqfQS-JxYiMCUgkpXIloKkXHC8BiZXVl48npoM-sNlGbX81kQZW2PUpaorg29ePD",
                    "icon_url_large": "Zdz9M__DRyWWgV4v0jFnggjSkxovIQ9CTRks-oaa8c6n-7f-xFJOFPXgbqfQS-JxZisCTgpodJ9iM0TaC8RoPismjOHv4IryciCMQ99Ag7WfHQ",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "<span style=\"color: #cccccc\">Rarity:</span> <span style=\"color: #2360D8\">Common</span><br><span style=\"color: #cccccc\">Quality: Lightly-Marked</span><br><br><span style=\"color: #ffff00\">Chains Collection</span><br><br><span style=\"color: #cc0000\">Gage Ninja Pack is required to apply this weapon skin</span>"
                        }
                    ],
                    "tradable": 1,
                    "name": "LEBENSAUGER .308 SNIPER RIFLE | Boreas, Lightly-Marked",
                    "name_color": "2360D8",
                    "type": "",
                    "market_name": "LEBENSAUGER .308 SNIPER RIFLE | Boreas, Lightly-Marked",
                    "market_hash_name": "LEBENSAUGER .308 SNIPER RIFLE | Boreas, Lightly-Marked",
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/218620/8fce45cbb0dee03e87cd30b96ac5e5c3d4b2c494.jpg",
                    "owner": 0
                }
            }
        },
        "252490": {
            "2": {
                "514130475692171870": {
                    "currency": 0,
                    "appid": 252490,
                    "contextid": "2",
                    "id": "514130475692171870",
                    "classid": "7309747678",
                    "instanceid": "0",
                    "amount": "1",
                    "status": 2,
                    "original_amount": "1",
                    "unowned_id": "514130475692175604",
                    "unowned_contextid": "2",
                    "background_color": "42413e",
                    "icon_url": "6TMcQ7eX6E0EZl2byXi7vaVKyDk_zQLX05x6eLCFM9neAckxGDf7qU2e2gu64OnAeQ7835Va42LHfCk4nReh8DEiv5dROaA6pbc2RPvubqHtsQ",
                    "icon_url_large": "6TMcQ7eX6E0EZl2byXi7vaVKyDk_zQLX05x6eLCFM9neAckxGDf7qU2e2gu64OnAeQ7835Va42LHfDY0jhyo8DEiv5dROaA6pbc2RPukIH1AjQ",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "<span style=\"color: #FF9800\">This is a skin for the <span style=\"color: #ffdba5\">Hoodie</span> item. You will be able to apply this skin at a repair bench or when you craft the item in game.</span><br><br><span style=\"color: #5098ce\">Breaks down into <span style=\"color: #ffffff\">1 x Cloth</span></span>"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "https://steamcommunity.com/sharedfiles/filedetails/?id=3495673412",
                            "name": "View Workshop Item"
                        }
                    ],
                    "name": "Island Assault Team Hoodie",
                    "name_color": "a7ec2e",
                    "type": "Workshop Item",
                    "market_name": "Island Assault Team Hoodie",
                    "market_hash_name": "Island Assault Team Hoodie",
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/252490/820be4782639f9c4b64fa3ca7e6c26a95ae4fd1c.jpg",
                    "owner": 0
                }
            }
        }
    },
    "currency": [],
    "hovers": false,
    "app_data": {
        "440": {
            "appid": 440,
            "name": "Team Fortress 2",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg",
            "link": "https://steamcommunity.com/app/440"
        },
        "730": {
            "appid": 730,
            "name": "Counter-Strike 2",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "link": "https://steamcommunity.com/app/730"
        },
        "753": {
            "appid": 753,
            "name": "Steam",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg",
            "link": "https://steamcommunity.com/app/753"
        },
        "218620": {
            "appid": 218620,
            "name": "PAYDAY 2",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/218620/8fce45cbb0dee03e87cd30b96ac5e5c3d4b2c494.jpg",
            "link": "https://steamcommunity.com/app/218620"
        },
        "252490": {
            "appid": 252490,
            "name": "Rust",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/252490/820be4782639f9c4b64fa3ca7e6c26a95ae4fd1c.jpg",
            "link": "https://steamcommunity.com/app/252490"
        },
        "375010": {
            "appid": 375010,
            "name": "Energy Balance",
            "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/375010/d6a7b5fb8bf98b5dc7ea4f0647965242d31d95db.jpg",
            "link": "https://steamcommunity.com/app/375010"
        }
    },
    "last_time": 1791570054,
    "last_listing": "544529777546726258"
}
```