# GET /market/actions (QueryListingsForItem)

Returns the active listings for an item.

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
> | `q` | string | Yes | Always `QueryListingsForItem` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | object | Yes | The listing query |
>
> **Query Fields**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0].appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[0].strItemName` | string | Yes | For modern grouped items, use the `market_bucket_group_id` (usually `G...`) returned by `QueryDescription`. Legacy or ungrouped items may use the market hash name. Do not substitute the per-variant `market_bucket_id` for a group ID. |
> | `[0].start` | number | Yes | The index of the first listing |
> | `[0].count` | number | No | The number of listings to return (20 by default) |
> | `[0].sort` | object | No | The sort |
> | `[0].sort.field` | number | No | The sort field |
> | `[0].sort.direction` | number | No | The sort direction |
> | `[0].sort.assetpropertyid` | number | No | The asset property ID used for sorting |
> | `[0].price` | object | No | The price filter |
> | `[0].filters` | object | No | Facet filters, keyed by facet category |
> | `[0].accessoryFilters` | object | No | Accessory filters, keyed by accessory type |
> | `[0].propertyFilters` | object | No | Asset-property filters keyed by property ID, e.g. `{ "2": { "property_id": 2, "float_min": 0, "float_max": 0.07 } }` |
> | `[0].propertyFilters.<property_id>.property_id` | number | Yes | The asset property ID from the item's `AssetPropertySchema` |
> | `[0].propertyFilters.<property_id>.float_min` | number | No | The minimum float value |
> | `[0].propertyFilters.<property_id>.float_max` | number | No | The maximum float value |
> | `[0].propertyFilters.<property_id>.int_min` | number | No | The minimum integer property value |
> | `[0].propertyFilters.<property_id>.int_max` | number | No | The maximum integer property value |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.more` | boolean | Whether more listings are available |
> | `data.start` | number | The index of the first listing |
> | `data.total_count` | number | The total number of listings |
> | `data.listings[]` | array | The listings |
> | `data.listings[].listingid` | string | The listing ID |
> | `data.listings[].unPrice` | number | The listing price in the minor currency unit |
> | `data.listings[].unFee` | number | The total fee in the minor currency unit |
> | `data.listings[].publisherFeeApp` | number | The AppID associated with the publisher fee |
> | `data.listings[].publisherFeePct` | number | The publisher fee percentage |
> | `data.listings[].eCurrency` | number | The currency code |
> | `data.listings[].strSubtotal` | string | The formatted listing price |
> | `data.listings[].enhanced_appearances[]` | array | The enhanced appearances |
> | `data.listings[].description` | object | The item description |
> | `data.listings[].bMine` | boolean | Whether the listing belongs to the authenticated user |
> | `data.listings[].unSteamFee` | number | The Steam fee in the minor currency unit |
> | `data.listings[].unPublisherFee` | number | The publisher fee in the minor currency unit |
> | `data.listings[].unPricePerUnit` | number | The price per unit in the minor currency unit |
> | `data.listings[].unFeePerUnit` | number | The fee per unit in the minor currency unit |
> | `data.listings[].unSteamFeePerUnit` | number | The Steam fee per unit in the minor currency unit |
> | `data.listings[].unPublisherFeePerUnit` | number | The publisher fee per unit in the minor currency unit |
> | `data.listings[].asset` | object | The asset |
> | `data.listings[].asset.id` | string | The asset ID |
> | `data.listings[].asset.assetid` | string | The asset ID |
> | `data.listings[].asset.instanceid` | string | The instance ID of the item |
> | `data.listings[].asset.classid` | string | The class ID of the item |
> | `data.listings[].asset.amount` | number | The quantity |
> | `data.listings[].asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.listings[].asset.contextid` | string | The context ID of the inventory |
> | `data.listings[].asset.asset_properties[]` | array | The asset properties |
> | `data.listings[].asset.asset_accessories[]` | array | The asset accessories |
> | `data.facets[]` | array | The facet counts |
> | `data.facets[].tag` | object | The facet tag |
> | `data.facets[].tag.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.facets[].tag.category` | string | The tag category |
> | `data.facets[].tag.internal_name` | string | The internal tag name |
> | `data.facets[].tag.localized_category_name` | string | The localized category name |
> | `data.facets[].tag.localized_tag_name` | string | The localized tag name |
> | `data.facets[].tag.color` | string | The tag color (hex) |
> | `data.facets[].listings` | number | The number of matching listings |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryListingsForItem&qp=%5B%7B%22appid%22%3A440%2C%22strItemName%22%3A%22Mann%20Co.%20Supply%20Crate%20Key%22%2C%22start%22%3A0%2C%22count%22%3A10%7D%5D
```
```json
{
    "data": {
        "more": false,
        "start": 0,
        "total_count": 1,
        "listings": [
            {
                "listingid": "320236238237690338",
                "unPrice": 179,
                "unFee": 25,
                "publisherFeeApp": 440,
                "publisherFeePct": 0.10000000149011612,
                "eCurrency": 1,
                "strSubtotal": "$2.04",
                "enhanced_appearances": [],
                "description": {
                    "appid": 440,
                    "classid": "101785959",
                    "instanceid": "11040578",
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
                    "tags": [],
                    "sealed": false,
                    "sealed_type": 0
                },
                "bMine": false,
                "unSteamFee": 8,
                "unPublisherFee": 17,
                "unPricePerUnit": 179,
                "unFeePerUnit": 25,
                "unSteamFeePerUnit": 8,
                "unPublisherFeePerUnit": 17,
                "asset": {
                    "id": "17883686031",
                    "assetid": "17883686031",
                    "instanceid": "11040578",
                    "classid": "101785959",
                    "amount": 1,
                    "appid": 440,
                    "contextid": "2",
                    "asset_properties": [],
                    "asset_accessories": []
                }
            }
        ],
        "facets": [
            {
                "tag": {
                    "appid": 440,
                    "category": "Quality",
                    "internal_name": "Unique",
                    "localized_category_name": "Quality",
                    "localized_tag_name": "Unique",
                    "color": "7D6D00"
                },
                "listings": 1
            },
            {
                "tag": {
                    "appid": 440,
                    "category": "Type",
                    "internal_name": "TF_T",
                    "localized_category_name": "Type",
                    "localized_tag_name": "Tool"
                },
                "listings": 1
            }
        ]
    }
}
```
