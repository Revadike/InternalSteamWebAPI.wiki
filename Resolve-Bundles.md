# GET /actions/ajaxresolvebundles

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/actions/ajaxresolvebundles`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `bundleids` | string | Yes | `TODO` |
> | `cc` | string | Yes | The country code of the region (e.g. `US`) |
> | `l` | string | Yes | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]packageids[]` | array | `TODO` |
> | `[]appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[]bundleid` | number | `TODO` |
> | `[]name` | string | The name |
> | `[]header_image_url` | string | URL of the header image |
> | `[]main_capsule` | string | URL of the main capsule image |
> | `[]initial_price` | number | `TODO` |
> | `[]final_price` | number | The final price |
> | `[]formatted_orig_price` | string | The original price (formatted) |
> | `[]formatted_final_price` | string | The final price (formatted) |
> | `[]discount_percent` | number | The discount percentage |
> | `[]bundle_base_discount` | number | `TODO` |
> | `[]available_windows` | boolean | Whether it is available on Windows |
> | `[]available_mac` | boolean | Whether it is available on macOS |
> | `[]available_linux` | boolean | Whether it is available on Linux |
> | `[]support_vrhmd` | boolean | Whether it supports VR headsets |
> | `[]support_vrhmd_only` | boolean | Whether it only supports VR headsets |
> | `[]creator_clan_ids[]` | array | The account IDs of the creator groups |
> | `[]localized_langs[]` | array | The localized languages |
> | `[]coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `[]library_asset` | string | URL of the library asset |
> | `[]no_main_cap` | boolean | Whether the main capsule is missing |

## Example
```
GET https://store.steampowered.com/actions/ajaxresolvebundles?bundleids=8077&cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
[
    {
        "packageids": [
            157309,
            295588,
            295591,
            397414,
            502632,
            642196
        ],
        "appids": [
            599140,
            919050,
            919051,
            1163770,
            1430990,
            1788370
        ],
        "bundleid": 8077,
        "name": "Graveyard Keeper Last Journey Edition",
        "header_image_url": "https://shared.fastly.steamstatic.com/store_item_assets/steam/bundles/8077/3rauymzcqbszl3wt/header_ratio.jpg?t=1681825407",
        "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/bundles/8077/3rauymzcqbszl3wt/capsule_616x353.jpg?t=1681825407",
        "initial_price": 6053,
        "final_price": 5146,
        "formatted_orig_price": "51,45€",
        "formatted_final_price": "51,46€",
        "discount_percent": 0,
        "bundle_base_discount": 15,
        "available_windows": true,
        "available_mac": true,
        "available_linux": true,
        "support_vrhmd": false,
        "support_vrhmd_only": false,
        "creator_clan_ids": [
            32946824,
            6858705
        ],
        "localized_langs": [],
        "coming_soon": false,
        "library_asset": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/599140/cf24c64388ff550c6d35f35643426e66be6aa622/library_capsule.jpg?t=1789490186",
        "no_main_cap": false,
        "deck_compatibility_category": 2
    }
]
```