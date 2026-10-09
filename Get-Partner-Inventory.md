# GET /tradeoffer/new/partnerinventory

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/tradeoffer/new/partnerinventory`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `referer` | Yes | Use `https://steamcommunity.com/tradeoffer/new/*` as value (mandatory) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `appid` | string | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `partner` | string | Yes | `TODO` |
> | `start` | string | Yes | The starting offset |
> | `contextid` | string | Yes | The context ID of the inventory |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `rgInventory` | object | `TODO` |
> | `rgInventory.:itemid` | object | The item, keyed by asset ID |
> | `rgInventory.:itemid.id` | string | The unique identifier |
> | `rgInventory.:itemid.classid` | string | The class ID of the item |
> | `rgInventory.:itemid.instanceid` | string | The instance ID of the item |
> | `rgInventory.:itemid.amount` | string | The amount |
> | `rgInventory.:itemid.hide_in_china` | number | `TODO` |
> | `rgInventory.:itemid.pos` | number | `TODO` |
> | `rgCurrency[]` | array | `TODO` |
> | `rgDescriptions` | object | `TODO` |
> | `rgDescriptions.:classid_instanceid` | object | The item description, keyed by `classid_instanceid` |
> | `rgDescriptions.:classid_instanceid.appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgDescriptions.:classid_instanceid.classid` | string | The class ID of the item |
> | `rgDescriptions.:classid_instanceid.instanceid` | string | The instance ID of the item |
> | `rgDescriptions.:classid_instanceid.icon_url` | string | URL of the icon |
> | `rgDescriptions.:classid_instanceid.icon_url_large` | string | URL of the large icon |
> | `rgDescriptions.:classid_instanceid.icon_drag_url` | string | `TODO` |
> | `rgDescriptions.:classid_instanceid.name` | string | The name |
> | `rgDescriptions.:classid_instanceid.market_name` | string | The market name of the item |
> | `rgDescriptions.:classid_instanceid.name_color` | string | The name color |
> | `rgDescriptions.:classid_instanceid.background_color` | string | The background color (hex) |
> | `rgDescriptions.:classid_instanceid.type` | string | The type |
> | `rgDescriptions.:classid_instanceid.tradable` | number | Whether the item is tradable |
> | `rgDescriptions.:classid_instanceid.marketable` | number | Whether the item is marketable |
> | `rgDescriptions.:classid_instanceid.commodity` | number | Whether the item is a commodity |
> | `rgDescriptions.:classid_instanceid.descriptions[]` | array | The item descriptions |
> | `rgDescriptions.:classid_instanceid.descriptions[].value` | string | The value |
> | `rgDescriptions.:classid_instanceid.actions[]` | array | The item actions |
> | `rgDescriptions.:classid_instanceid.actions[].name` | string | The name |
> | `rgDescriptions.:classid_instanceid.actions[].link` | string | The URL |
> | `rgAppInfo` | object | `TODO` |
> | `rgAppInfo.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgAppInfo.name` | string | The name |
> | `rgAppInfo.icon` | string | URL of the icon |
> | `rgAppInfo.link` | string | The URL |
> | `more` | boolean | Whether there are more results |
> | `more_start` | boolean | `TODO` |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message |

## Example
```
GET https://steamcommunity.com/tradeoffer/new/partnerinventory?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&appid=753&partner=76561198042965266&start=0&contextid=1
```
```json
{
    "success": true,
    "rgInventory": {
        "3229667243270056556": {
            "id": "3229667243270056556",
            "classid": "1374054291",
            "instanceid": "0",
            "amount": "1",
            "hide_in_china": 1,
            "pos": 1
        },
        "3229667243270056566": {
            "id": "3229667243270056566",
            "classid": "1385844114",
            "instanceid": "0",
            "amount": "1",
            "hide_in_china": 1,
            "pos": 2
        },
        "3229667243270056419": {
            "id": "3229667243270056419",
            "classid": "1256857971",
            "instanceid": "0",
            "amount": "1",
            "hide_in_china": 1,
            "pos": 3
        }
    },
    "rgCurrency": [],
    "rgDescriptions": {
        "1374054291_0": {
            "appid": "753",
            "classid": "1374054291",
            "instanceid": "0",
            "icon_url": "U8721VM7p9C2v1o6cKJ4qEnGqnE7IoTQgZI-VTdwyTBeimAcIowbqB-harb00MN0fddiCJoFB3O541FNc9ZPYXYjjL7UqfFEwOphZact0uOrCP6Jq1pV",
            "icon_url_large": "U8721VM7p9C2v1o6cKJ4qEnGqnE7IoTQgZI-VTdwyTBeimAcIowbqB-harb00MN0fddiCJoFB3O541FJcdFPanQ-yKTD8boNzO5ia6gu1OKvDV-el4VwmQ",
            "icon_drag_url": "",
            "name": "American Conquest",
            "market_name": "",
            "name_color": "",
            "background_color": "",
            "type": "Gift",
            "tradable": 1,
            "marketable": 0,
            "commodity": 0,
            "descriptions": [
                {
                    "value": "In American Conquest, Players set sail from Europe to discover new world and conquer its innumerable riches."
                }
            ],
            "actions": [
                {
                    "name": "View in store",
                    "link": "https://store.steampowered.com/app/115210/American_Conquest/"
                }
            ]
        },
        "1385844114_0": {
            "appid": "753",
            "classid": "1385844114",
            "instanceid": "0",
            "icon_url": "U8721VM7p9C2v1o6cKJ4qEnGqnE7IoTQgZI-VTdwyTBeimAcIowbqB-harb00MN0ftdiCJoFB3O541FNc9ZPYXYjjL7UqfFEwOphZact0uSuD3zk0Wmr",
            "icon_url_large": "U8721VM7p9C2v1o6cKJ4qEnGqnE7IoTQgZI-VTdwyTBeimAcIowbqB-harb00MN0ftdiCJoFB3O541FJcdFPanQ-yKTD8boNzO5ia6gu1OKoCFgqNsl2oQ",
            "icon_drag_url": "",
            "name": "American Conquest: Fight Back",
            "market_name": "",
            "name_color": "",
            "background_color": "",
            "type": "Gift",
            "tradable": 1,
            "marketable": 0,
            "commodity": 0,
            "descriptions": [
                {
                    "value": "American Conquest: Fight Back is the sequel to American Conquest. The most significant events of that glorious time have found their way into this title."
                }
            ],
            "actions": [
                {
                    "name": "View in store",
                    "link": "https://store.steampowered.com/app/115220/American_Conquest_Fight_Back/"
                }
            ]
        },
        "1256857971_0": {
            "appid": "753",
            "classid": "1256857971",
            "instanceid": "0",
            "icon_url": "v5fUV_POdKlX5Ebn7CO3LgHCW4VYI9BucBjNPL8eSpgVwo-lYcJN4nUkuAp6Cy9iZl6_GRLGgiNYM043olg_XzdOQ5U-beimL1n5CyRxLW2cr9pnJ1_-DJ4",
            "icon_url_large": "v5fUV_POdKlX5Ebn7CO3LgHCW4VYI9BucBjNPL8eSpgVwo-lYcJN4nUkuAp6Cy9iZl6_GRLGgiNYM043olg_XzdOQ5U-beOiPk7pFW9ELmePsZyRAw",
            "icon_drag_url": "",
            "name": "Cossacks: Back to War",
            "market_name": "",
            "name_color": "",
            "background_color": "",
            "type": "Gift",
            "tradable": 1,
            "marketable": 0,
            "commodity": 0,
            "descriptions": [
                {
                    "type": "html",
                    "value": "Includes 2 items: <a href=\"https://store.steampowered.com/app/4850/Cossacks_Back_to_War/\">Cossacks: Back to War</a>, <a href=\"https://store.steampowered.com/app/4856/Cossacks_Campaign_Expansion/\">Cossacks: Campaign Expansion</a>"
                }
            ]
        }
    },
    "rgAppInfo": {
        "appid": 753,
        "name": "Steam",
        "icon": "https://cdn.akamai.steamstatic.com/steamcommunity/public/images/apps/753/135dc1ac1cd9763dfc8ad52f4e880d2ac058a36c.jpg",
        "link": "https://steamcommunity.com/app/753"
    },
    "more": false,
    "more_start": false
}
```