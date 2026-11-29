# GET /market/actions (Search)

Searches market items.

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
> | `q` | string | Yes | Always `Search` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | object | Yes | The search query |
>
> **Query Fields**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0].appid` | number | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[0].strQuery` | string | No | The search text |
> | `[0].start` | number | Yes | The index of the first result |
> | `[0].count` | number | Yes | The number of results to return |
> | `[0].sort` | number | No | The sort field |
> | `[0].direction` | number | No | The sort direction (`0` = descending, `1` = ascending) |
> | `[0].bSearchDescriptions` | boolean | No | Whether to search item descriptions |
> | `[0].searchDescriptionSort` | object | No | The description sort |
> | `[0].searchDescriptionSort.field` | number | No | The description sort field |
> | `[0].searchDescriptionSort.direction` | number | No | The description sort direction |
> | `[0].searchDescriptionSort.assetpropertyid` | number | No | The asset property ID used for sorting |
> | `[0].price` | object | No | The price filter |
> | `[0].price.eCurrency` | number | No | The currency code |
> | `[0].price.unMin` | number | No | The minimum price in the minor currency unit |
> | `[0].price.unMax` | number | No | The maximum price in the minor currency unit |
> | `[0].filters` | object | No | Facet filters, keyed by facet category |
> | `[0].accessoryFilters` | object | No | Accessory filters, keyed by accessory type |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.start` | number | The index of the first result |
> | `data.total_count` | number | The total number of results |
> | `data.grouping` | number | The grouping mode |
> | `data.facets[]` | array | The facet counts |
> | `data.results[]` | array | The results |
> | `data.results[].strHash` | string | The market hash name of the item |
> | `data.results[].cSellOrders` | number | The number of sell orders |
> | `data.results[].cBuyOrders` | number | The number of buy orders |
> | `data.results[].unSteamFee` | number | The Steam fee in the minor currency unit |
> | `data.results[].unPublisherFee` | number | The publisher fee in the minor currency unit |
> | `data.results[].eCurrency` | number | The currency code |
> | `data.results[].strMinSellSubtotal` | string | The formatted lowest sell price |
> | `data.results[].asset_description` | object | The item description |
> | `data.results[].asset_description.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.results[].asset_description.classid` | string | The class ID of the item |
> | `data.results[].asset_description.background_color` | string | The background color (hex) |
> | `data.results[].asset_description.icon_url` | string | URL of the icon |
> | `data.results[].asset_description.descriptions[]` | array | The item descriptions |
> | `data.results[].asset_description.tradable` | boolean | Whether the item is tradable |
> | `data.results[].asset_description.actions[]` | array | The item actions |
> | `data.results[].asset_description.owner_descriptions[]` | array | The owner descriptions |
> | `data.results[].asset_description.owner_actions[]` | array | The owner actions |
> | `data.results[].asset_description.fraudwarnings[]` | array | The fraud warnings |
> | `data.results[].asset_description.name` | string | The name |
> | `data.results[].asset_description.name_color` | string | The name color (hex) |
> | `data.results[].asset_description.type` | string | The type |
> | `data.results[].asset_description.market_name` | string | The market name of the item |
> | `data.results[].asset_description.market_hash_name` | string | The market hash name of the item |
> | `data.results[].asset_description.market_actions[]` | array | The market actions |
> | `data.results[].asset_description.commodity` | boolean | Whether the item is a commodity |
> | `data.results[].asset_description.tags[]` | array | The item tags |
> | `data.results[].asset_description.market_bucket_group_name` | string | The market bucket group name |
> | `data.results[].asset_description.market_bucket_group_id` | string | The market bucket group ID |
> | `data.results[].app` | object | The app |
> | `data.results[].app.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.results[].app.strName` | string | The app name |
> | `data.results[].app.strIcon` | string | URL of the app icon |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=Search&qp=%5B%7B%22appid%22%3A5045040%2C%22count%22%3A2%2C%22start%22%3A0%2C%22sort%22%3A0%2C%22direction%22%3A0%7D%5D
```
```json
{
    "data": {
        "start": 0,
        "total_count": 266,
        "grouping": 1,
        "facets": [],
        "results": [
            {
                "strHash": "Mythic Egg",
                "cSellOrders": 110,
                "cBuyOrders": 0,
                "unSteamFee": 1,
                "unPublisherFee": 3,
                "eCurrency": 1,
                "strMinSellSubtotal": "$0.43",
                "asset_description": {
                    "appid": 5045040,
                    "classid": "9247025833",
                    "background_color": "",
                    "icon_url": "TjLqdw4Y3_mwlUEpD8-lYCvwyiJK1AHaj7KwHdMjcGUQ47DEqQ9Nw6aT13_r6bSyK1DGDzBnd8Aira2A88rz06PZbcUo2h9IafntCJV9liwJ0BOIfUpDgp56uwO-1wOCHUFpj1LGs37zpn-Wd8p3bTW_hKgcY6oxNg",
                    "descriptions": [],
                    "tradable": true,
                    "actions": [],
                    "owner_descriptions": [],
                    "owner_actions": [],
                    "fraudwarnings": [],
                    "name": "Mythic Egg",
                    "name_color": "FB6B99",
                    "type": "",
                    "market_name": "Mythic Egg",
                    "market_hash_name": "Mythic Egg",
                    "market_actions": [],
                    "commodity": false,
                    "tags": [],
                    "market_bucket_group_name": "Mythic Egg",
                    "market_bucket_group_id": ""
                },
                "app": {
                    "appid": 5045040,
                    "strName": "Traymon World: Taskbar Monster RPG",
                    "strIcon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5045040/e12e9bdbd22b01e7439ffd3fc0dbb1996241382e.jpg"
                }
            },
            {
                "strHash": "Legendary Egg",
                "cSellOrders": 87,
                "cBuyOrders": 0,
                "unSteamFee": 1,
                "unPublisherFee": 1,
                "eCurrency": 1,
                "strMinSellSubtotal": "$0.07",
                "asset_description": {
                    "appid": 5045040,
                    "classid": "9245691083",
                    "background_color": "",
                    "icon_url": "TjLqdw4Y3_mwlUEpD8-lYCvwyiJK1AHaj7KwHdMjcGUQ47DEqQ9Nw6aT13_r6bSyIADHDjQ1IMJy-qyK856k3_bbast50kJNPq7sW5JyliwL0hmJfBkV0p97u1i_21HRHRdp2FaX4H2urynDKZsjazW_hKgYpm1nNg",
                    "descriptions": [],
                    "tradable": true,
                    "actions": [],
                    "owner_descriptions": [],
                    "owner_actions": [],
                    "fraudwarnings": [],
                    "name": "Legendary Egg",
                    "name_color": "FFE6A7",
                    "type": "",
                    "market_name": "Legendary Egg",
                    "market_hash_name": "Legendary Egg",
                    "market_actions": [],
                    "commodity": false,
                    "tags": [],
                    "market_bucket_group_name": "Legendary Egg",
                    "market_bucket_group_id": ""
                },
                "app": {
                    "appid": 5045040,
                    "strName": "Traymon World: Taskbar Monster RPG",
                    "strIcon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5045040/e12e9bdbd22b01e7439ffd3fc0dbb1996241382e.jpg"
                }
            }
        ]
    }
}
```
