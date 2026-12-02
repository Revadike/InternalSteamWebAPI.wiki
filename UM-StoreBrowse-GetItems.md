# GET /um/StoreBrowse/GetItems/

Calls the `StoreBrowse.GetItems` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetItems/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetItems_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetItems_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ids` | array (object (`StoreItemID`)) | 1 | A list of store item IDs (`appid`, `packageid` or `bundleid`) |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetItems_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `store_items` | array (object (`StoreItem`)) | 1 | The store items |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/StoreBrowse/GetItems/?input_protobuf_encoded=CgUI6NiKAQoFCN75wAEKBQjmp%2FkBEg0KB2VuZ2xpc2gaAk5MGgA%3D
```
```json
{
    "ids": [
        {
            "appid": 2272360
        },
        {
            "appid": 3161310
        },
        {
            "appid": 4084710
        }
    ],
    "context": {
        "language": "english",
        "country_code": "NL"
    },
    "data_request": {}
}
```
`X-eresult: 1`
```json
{
    "store_items": [
        {
            "item_type": 0,
            "id": 2272360,
            "success": 1,
            "visible": true,
            "name": "Warhammer 40,000: Dawn of War IV",
            "store_url_path": "app/2272360/Warhammer_40000_Dawn_of_War_IV",
            "store_url_slug": "Warhammer_40000_Dawn_of_War_IV",
            "appid": 2272360,
            "type": 0,
            "related_items": {
                "demo_appid": [
                    5596210
                ],
                "demos": [
                    {
                        "appid": 5596210,
                        "show_above_purchase": true
                    }
                ]
            },
            "content_descriptorids": [
                2,
                5
            ],
            "categories": {
                "supported_player_categoryids": [
                    2,
                    1,
                    49,
                    "..."
                ],
                "feature_categoryids": [
                    22,
                    66,
                    67,
                    "..."
                ]
            },
            "is_coming_soon": true,
            "best_purchase_option": {
                "packageid": 815160,
                "purchase_option_name": "Warhammer 40,000: Dawn of War IV",
                "final_price_in_cents": "5399",
                "original_price_in_cents": "5999",
                "formatted_final_price": "53,99€",
                "formatted_original_price": "59,99€",
                "discount_pct": 10,
                "active_discounts": [
                    {
                        "discount_amount": "600",
                        "discount_description": "#discount_desc_preset_prepurchase",
                        "discount_end_date": 1796313600
                    }
                ],
                "user_can_purchase_as_gift": true
            }
        },
        {
            "item_type": 0,
            "id": 3161310,
            "success": 1,
            "visible": true,
            "name": "Hela: of Mice & Magic",
            "store_url_path": "app/3161310/Hela_of_Mice_Magic",
            "store_url_slug": "Hela_of_Mice_Magic",
            "appid": 3161310,
            "type": 0,
            "categories": {
                "supported_player_categoryids": [
                    2,
                    1,
                    9,
                    "..."
                ],
                "feature_categoryids": [
                    22,
                    23,
                    43,
                    "..."
                ],
                "controller_categoryids": [
                    28,
                    60
                ]
            },
            "best_purchase_option": {
                "packageid": 1121939,
                "purchase_option_name": "Hela",
                "final_price_in_cents": "2549",
                "original_price_in_cents": "2999",
                "formatted_final_price": "25,49€",
                "formatted_original_price": "29,99€",
                "discount_pct": 15,
                "active_discounts": [
                    {
                        "discount_amount": "450",
                        "discount_description": "#discount_desc_preset_launch",
                        "discount_end_date": 1797357602
                    }
                ],
                "user_can_purchase_as_gift": true
            }
        },
        {
            "item_type": 0,
            "id": 4084710,
            "success": 1,
            "visible": true,
            "name": "Rayman Legends Retold",
            "store_url_path": "app/4084710/Rayman_Legends_Retold",
            "store_url_slug": "Rayman_Legends_Retold",
            "appid": 4084710,
            "type": 0,
            "categories": {
                "supported_player_categoryids": [
                    2,
                    1,
                    49,
                    "..."
                ],
                "feature_categoryids": [
                    22,
                    29,
                    65,
                    "..."
                ],
                "controller_categoryids": [
                    28,
                    57,
                    58,
                    "..."
                ]
            },
            "is_coming_soon": true,
            "best_purchase_option": {
                "packageid": 1603344,
                "purchase_option_name": "Rayman Legends Retold - Standard Edition",
                "final_price_in_cents": "3999",
                "formatted_final_price": "39,99€",
                "user_can_purchase_as_gift": true
            }
        }
    ]
}
```
