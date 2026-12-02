# GET /um/StoreMarketing/GetItemsToFeature/

Calls the `StoreMarketing.GetItemsToFeature` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreMarketing/GetItemsToFeature/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreMarketing_GetItemsToFeature_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storemarketing.proto) protobuf message |
>
> **Message**: `CStoreMarketing_GetItemsToFeature_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 2 | The data to include in the response |
> | `include_spotlights` | object (`CStoreMarketing_GetItemsToFeature_Request_SpotlightFilter`) | 5 | A `CStoreMarketing_GetItemsToFeature_Request_SpotlightFilter` object |
> | `include_dailydeals` | bool | 6 | `TODO` |
> | `include_top_specials_count` | int32 | 7 | `TODO` |
> | `include_purchase_recommendations` | bool | 8 | Whether to include purchase recommendations |
> | `additional_purchase_item_ids` | array (object (`StoreItemID`)) | 9 | A list of `StoreItemID` objects |

## Response
> ### 200 OK
>
> **Message**: `CStoreMarketing_GetItemsToFeature_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `spotlights` | array (object (`CStoreMarketing_GetItemsToFeature_Response_Spotlight`)) | 1 | A list of `CStoreMarketing_GetItemsToFeature_Response_Spotlight` objects |
> | `daily_deals` | array (object (`StoreCapsule`)) | 2 | A list of `StoreCapsule` objects |
> | `specials` | array (object (`StoreCapsule`)) | 3 | A list of `StoreCapsule` objects |
> | `purchase_recommendations` | array (object (`StoreCapsule`)) | 4 | A list of `StoreCapsule` objects |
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
GET https://store.steampowered.com/um/StoreMarketing/GetItemsToFeature/?input_protobuf_encoded=Cg0KB2VuZ2xpc2gaAk5MEgUIAYABAUAB
```
```json
{
    "context": {
        "language": "english",
        "country_code": "NL"
    },
    "data_request": {
        "include_assets": true,
        "apply_user_filters": true
    },
    "include_purchase_recommendations": true
}
```
`X-eresult: 1`
```json
{
    "purchase_recommendations": [
        {
            "item_id": {
                "appid": 50970
            },
            "item": {
                "item_type": 0,
                "id": 50970,
                "success": 1,
                "visible": true,
                "name": "Mystery Case Files: Madame Fate®",
                "store_url_path": "app/50970/Mystery_Case_Files_Madame_Fate",
                "store_url_slug": "Mystery_Case_Files_Madame_Fate",
                "appid": 50970,
                "type": 0,
                "categories": {
                    "supported_player_categoryids": [
                        2
                    ],
                    "feature_categoryids": [
                        62
                    ]
                },
                "assets": {
                    "asset_url_format": "steam/apps/50970/${FILENAME}?t=1764249699",
                    "small_capsule": "capsule_231x87.jpg",
                    "header": "header.jpg",
                    "library_capsule": "portrait.png",
                    "community_icon": "2434480df90ff65c16bedece7a6ec67532ca4c0c",
                    "page_background_path": "app/50970?t=1764249699",
                    "last_modified": 1764249699
                },
                "best_purchase_option": {
                    "packageid": 4208,
                    "purchase_option_name": "Mystery Case Files: Madame Fate",
                    "final_price_in_cents": "975",
                    "formatted_final_price": "9,75€",
                    "user_can_purchase_as_gift": true
                }
            }
        },
        {
            "item_id": {
                "appid": 4905010
            },
            "item": {
                "item_type": 0,
                "id": 4905010,
                "success": 1,
                "visible": true,
                "name": "Dean Archer Stories: The Missing Detective",
                "store_url_path": "app/4905010/Dean_Archer_Stories_The_Missing_Detective",
                "store_url_slug": "Dean_Archer_Stories_The_Missing_Detective",
                "appid": 4905010,
                "type": 0,
                "categories": {
                    "supported_player_categoryids": [
                        2
                    ],
                    "feature_categoryids": [
                        64,
                        67,
                        68,
                        "..."
                    ]
                },
                "assets": {
                    "asset_url_format": "steam/apps/4905010/${FILENAME}?t=1795827547",
                    "main_capsule": "168c0546fea1ff607e4deadc4a676edc45482fc7/capsule_616x353.jpg",
                    "small_capsule": "fe3a0e400daeed7312c5290d5ee628f1edc321b7/capsule_231x87.jpg",
                    "header": "93568afec731d78016d49c48dc6a36b40402a621/header.jpg",
                    "page_background": "bf905d44140bc03f7b12504e99a026b89072ea16/page_bg_v6.jpg",
                    "hero_capsule": "a4f9d46ea6e6d4eed01c49527c2b02a16f3ae63c/hero_capsule.jpg",
                    "hero_capsule_2x": "a4f9d46ea6e6d4eed01c49527c2b02a16f3ae63c/hero_capsule_2x.jpg",
                    "library_capsule": "365cf03111f51305676a0b4263c01a33c6c5743b/library_capsule.jpg",
                    "library_capsule_2x": "365cf03111f51305676a0b4263c01a33c6c5743b/library_capsule_2x.jpg",
                    "library_hero": "c5f9f1d4240b2cf2961d491dbd50580b6dfe57e0/library_hero.jpg",
                    "library_hero_2x": "c5f9f1d4240b2cf2961d491dbd50580b6dfe57e0/library_hero_2x.jpg",
                    "community_icon": "c5485641e9f94312266c7c8f409975394f3f5a6f",
                    "page_background_path": "app/4905010?t=1795827547",
                    "raw_page_background": "bf905d44140bc03f7b12504e99a026b89072ea16/page_bg_raw.jpg",
                    "main_capsule_2x": "168c0546fea1ff607e4deadc4a676edc45482fc7/capsule_616x353_2x.jpg",
                    "small_capsule_2x": "fe3a0e400daeed7312c5290d5ee628f1edc321b7/capsule_231x87_2x.jpg",
                    "header_2x": "93568afec731d78016d49c48dc6a36b40402a621/header_2x.jpg",
                    "last_modified": 1795827547
                },
                "best_purchase_option": {
                    "packageid": 1703039,
                    "purchase_option_name": "Historias de Dean Archer: El Detective Desaparecido",
                    "final_price_in_cents": "109",
                    "formatted_final_price": "1,09€",
                    "user_can_purchase_as_gift": true
                }
            }
        },
        {
            "item_id": {
                "appid": 99120
            },
            "item": {
                "item_type": 0,
                "id": 99120,
                "success": 1,
                "visible": true,
                "name": "Yar's Revenge",
                "store_url_path": "app/99120/Yars_Revenge",
                "store_url_slug": "Yars_Revenge",
                "appid": 99120,
                "type": 0,
                "categories": {
                    "supported_player_categoryids": [
                        2,
                        1,
                        24
                    ],
                    "feature_categoryids": [
                        22,
                        44,
                        62
                    ],
                    "controller_categoryids": [
                        18
                    ]
                },
                "assets": {
                    "asset_url_format": "steam/apps/99120/${FILENAME}?t=1713976636",
                    "main_capsule": "capsule_616x353.jpg",
                    "small_capsule": "capsule_231x87.jpg",
                    "header": "header.jpg",
                    "page_background": "page_bg_generated_v6b.jpg",
                    "hero_capsule": "hero_capsule.jpg",
                    "library_capsule": "library_600x900.jpg",
                    "library_capsule_2x": "library_600x900_2x.jpg",
                    "library_hero": "library_hero.jpg",
                    "library_hero_2x": "library_hero_2x.jpg",
                    "community_icon": "6313f5292638b1f4e0a383894e89c53fe3de3623",
                    "page_background_path": "app/99120?t=1713976636",
                    "raw_page_background": "page_bg_raw.jpg",
                    "header_2x": "header.jpg",
                    "last_modified": 1713976636
                },
                "best_purchase_option": {
                    "bundleid": 39500,
                    "purchase_option_name": "Yars Franchise Bundle",
                    "final_price_in_cents": "89",
                    "original_price_in_cents": "899",
                    "formatted_final_price": "0,89€",
                    "formatted_original_price": "8,99€",
                    "discount_pct": 90,
                    "bundle_discount_pct": 10,
                    "price_before_bundle_discount": "999",
                    "formatted_price_before_bundle_discount": "9,99€",
                    "active_discounts": [
                        {
                            "discount_amount": "900",
                            "discount_description": "#discount_desc_preset_special",
                            "discount_end_date": 1796666400
                        }
                    ],
                    "user_can_purchase_as_gift": true,
                    "combined_discount_pct": 91
                }
            }
        },
        "..."
    ]
}
```
